---
alwaysApply: true
---

# DDD Architecture Coding Guidelines

This project follows **Domain Driven Design (DDD)** with a strict layered architecture and aggregation rules.

When generating or modifying code, you **must** strictly follow the architecture, aggregation rules, and design conventions defined in this document.

The overall goals are:

- **High cohesion**, **low coupling**
- **Consistent design patterns** across the system
- **Strict layering & aggregation boundaries**
- **Re‑use of global design patterns**, not copy‑paste or ad‑hoc styles

---

## 1. System Architecture & Layering

### 1.1 Layers

The project uses a four‑layer DDD architecture:

```text
┌─────────────────────────────────────────┐
│         Adapter Layer                   │
│  - Controller (Web controllers)        │
│  - Listener (Event listeners)          │
│  - Converter (DTO <-> Command/Query)   │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│      Application Layer                  │
│  - CommandHandler                       │
│  - QueryHandler                         │
│  - Command                              │
│  - Query                                │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│        Domain Layer                     │
│  - AggregateRoot                        │
│  - Entity                               │
│  - VO (Value Object)                    │
│  - Repository (interfaces)              │
│  - Service (domain services)            │
│  - Event (domain events)                │
│  - Exception (domain exceptions)        │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│    Infrastructure Layer                 │
│  - Repository implementations (JPA)     │
│  - Database configuration               │
└─────────────────────────────────────────┘
```

### 1.2 Dependency Direction

Logical dependency direction:

```text
Adapter → Application → Domain → Infrastructure
```

Layer dependency rules:

```text
| Layer          | Allowed Dependencies         |
| -------------- | ---------------------------- |
| Adapter        | Application (and DTO/VO)     |
| Application    | Domain                       |
| Domain         | Infrastructure contracts (*) |
| Infrastructure | None (only framework / infra)|
```

**Mandatory constraints:**

- Dependencies **can only go downward**
- **Upward** dependency is **strictly forbidden**
- **Cross‑layer direct access is forbidden**

#### Examples

**❌ Forbidden**

```text
Domain   → Application
Application → Adapter
Adapter  → Infrastructure (direct)
```

**✔ Allowed**

```text
Adapter   → Application
Application → Domain
Domain    → Infrastructure (interfaces / repositories)
```

---

## 2. Request Processing Flow

All **web requests** must follow this pipeline and you must not bypass it:

```text
Controller (Adapter Layer)
      ↓
MapStruct Mapper (Converter)
      ↓
Command / Query (Application Layer)
      ↓
CommandHandler / QueryHandler
      ↓
Domain Service / Aggregate
```

**Important:**

- The **web layer request object** (`*Request`) is **never** passed directly into the domain.
- Requests are first converted to **Application Commands / Queries** via **MapStruct**.
- Command / Query fields should be **close to the AggregateRoot model**, **not** the web DTO shape.
- The Application handler orchestrates domain operations and transactions.
- All **business logic** lives in **Domain** (AggregateRoot / Entity / VO / DomainService).

---

## 3. Layer Responsibilities

### 3.1 Adapter Layer

**Location:** `adapter/`

**Responsibilities:**

- Receive external requests (HTTP, messages, etc.)
- Validate and parse basic input (e.g. `@Valid`, primitive checks)
- Convert **request objects** to **Application Commands / Queries** via **MapStruct**
- Convert **domain / application results** to **response DTOs**
- **Must not contain business logic**

**Components:**

- `*Controller` – web controllers
- `*Listener` – event listeners
- `*Converter` – MapStruct mappers between DTO and Command/Query or Response

**Typical controller example:**

```java
@RestController
@RequestMapping("/admin/product-catalog/product")
@RequiredArgsConstructor
public class AdminProductController {
    private final ProductCommandHandler productCommandHandler;

    @PostMapping("/create-product")
    public Result<String> createProduct(@Valid @RequestBody CreateProductCommandRequest request) {
        // 1. Convert request to application command (MapStruct)
        CreateProductCommand command = CreateProductCommandConverter.INSTANCE.toCommand(request);

        // 2. Delegate to application handler
        String result = productCommandHandler.handle(command);

        // 3. Wrap and return response
        return Result.ok(result);
    }
}
```

---

### 3.2 Application Layer

**Location:** `application/`

**Responsibilities:**

- Orchestrate domain objects to complete **use cases**
- Define **Commands** and **Queries** close to the **aggregate model**
- Handle **transactions** (e.g. `@Transactional` on handlers)
- Perform input validation at **use‑case level**
- Must **not** contain detailed domain business logic (that belongs in Domain)

**Components:**

- `*CommandHandler` – write operations (CUD)
- `*QueryHandler` – read operations
- `*Command` – command objects encapsulating write parameters
- `*Query` – query objects encapsulating read parameters / pagination

**Key rules:**

- Handlers typically expose `handle(Command command)` or `handle(Query query)`.
- CommandHandler methods should be annotated:

```java
@Transactional(rollbackFor = Exception.class)
```

- Validation logic should be in private methods like `validateCommand(command)`.
- Handlers interact with aggregates via **repositories** and **domain services**.

**Sample CommandHandler:**

```java
@Service
@RequiredArgsConstructor
public class ProductCommandHandler implements ICommandHandler {

    private final ProductAggRepository productAggRepository;
    private final ProductService productService;

    @Transactional(rollbackFor = Exception.class)
    public String handle(CreateProductCommand command) {
        // 1. Validate command
        validateCommand(command);

        // 2. Create aggregate root
        ProductAgg productAgg = ProductAgg.create(
            command.getName(),
            command.getCategory(),
            command.getDescription()
        );

        // 3. Persist aggregate
        productAgg = productAggRepository.save(productAgg);

        return String.valueOf(productAgg.getId());
    }

    private void validateCommand(CreateProductCommand command) {
        AssertUtils.notNull(command, ProductErrorCode.PLACEHOLDER_ERROR);
        // additional field validation if needed
    }
}
```

**Important mapping rule:**

- The **Command / Query** structure should be **aligned with the AggregateRoot and VO model**, **not** with the raw web DTO.
- The **Adapter layer** is responsible for translating between API shape and the **application command/query shape**.

---

### 3.3 Domain Layer

**Location:** `domain/`

**Responsibilities:**

- Contain all **core business logic**
- Define **business rules and invariants**
- Be independent from higher layers (Adapter/Application)
- Only depend on:
  - **Domain contracts** (repositories, services)
  - Shared libraries (`com.kpx.ddd.domain.*`, `com.kpx.common.exception.*`, `com.kpx.common.util.*`)
  - JPA annotations for entities where needed

**Components:**

- `*Agg` – AggregateRoot
- `*Entity` – Entity inside one aggregate
- `*VO` – Value Objects acting as **safe parameters** and **cross‑layer contracts**
- `*Repository` – repository interfaces
- `*Service` – domain services, especially cross‑aggregate logic
- `*Event` – domain events
- `*ErrorCode` / exceptions – domain error codes / exception mapping

**Strict aggregation rules:**

- **Entity objects may only be operated inside their own Aggregate.**
  - No cross‑aggregate direct `Entity` manipulation.
  - Cross‑aggregate operations must go through **Domain Services** and operate on **Aggregates**, not raw Entities.
- **Aggregate methods may only accept VO objects or primitive types as parameters.**
  - Do **not** pass another aggregate’s `Entity` directly.
  - Use appropriate `*VO` to pass data between aggregates and upper layers.
- Domain `VO` objects are visible to **upper layers** and used as the **parameter/return types** for domain operations.

---

### 3.4 Infrastructure Layer

**Location:** `infrastructure/`

**Responsibilities:**

- Provide technical implementations of repository interfaces (JPA, DB access)
- Provide database configuration and other technical concerns
- Must not contain business rules

**Components:**

- JPA repository implementations
- QueryDSL / custom repository implementations
- Data source / transaction / ORM configuration

---

## 4. Aggregates, Entities, VO, Events

### 4.1 AggregateRoot (`*Agg`)

**Naming:** `*Agg`, e.g. `ProductAgg`, `RegionAgg`

**Responsibilities:**

- Define the **consistency boundary**
- Encapsulate core **business logic and rules**
- Publish domain events
- Own and manage its **Entities**

**Rules:**

- Must extend `AggregateRoot<IdType>`.
- Usually annotated with `@Entity` and `@Table`.
- Must provide a **static `create(...)` method** for initialization.
- The `create` method:
  - Initializes the aggregate state
  - Generates the **ID** via `com.kpx.common.util.IDGenerator#nextSnowFlakeID`
  - Validates invariants (e.g., `validateRequiredFields()`)
  - Registers domain events with `registerEvent(...)`
- Business methods are **instance methods**.
- Validation methods are **private** and **specifically named** (e.g. `validateRequiredFields()`).
- For cross‑aggregate operations, use **Domain Services**, not direct references.

**Example:**

```java
@Entity
@Table(name = "kpx_product")
public class ProductAgg extends AggregateRoot<Long> {

    private String name;
    private String category;
    private String description;
    private List<ProductItemEntity> items;

    public static ProductAgg create(String name, String category, String description) {
        ProductAgg aggregate = new ProductAgg();
        aggregate.id = IDGenerator.nextSnowFlakeID();
        aggregate.name = name;
        aggregate.category = category;
        aggregate.description = description;

        aggregate.validateRequiredFields();

        // Publish domain event (see Event rules below)
        aggregate.registerEvent(ProductCreatedEvent.create(aggregate));

        return aggregate;
    }

    public void update(String name, String category, String description) {
        this.name = name;
        this.category = category;
        this.description = description;
        validateRequiredFields();
        registerEvent(ProductUpdatedEvent.create(this));
    }

    private void validateRequiredFields() {
        AssertUtils.notNull(name, ProductErrorCode.PRODUCT_NAME_EMPTY);
        AssertUtils.notNull(category, ProductErrorCode.PRODUCT_CATEGORY_EMPTY);
        AssertUtils.notNull(description, ProductErrorCode.PRODUCT_DESCRIPTION_EMPTY);
    }
}
```

---

### 4.2 Entity (`*Entity`)

**Naming:** `*Entity`, e.g. `ProductItemEntity`, `PriceVersionEntity`

**Responsibilities:**

- Represent an object **inside a single aggregate**
- Have a unique identifier
- Belong to a specific AggregateRoot (via associations)

**Rules:**

- Must extend `AbstractEntity<IdType>`.
- Must use `@Entity` and `@Table`.
- Is associated with its AggregateRoot through JPA relations (`@OneToMany`, `@OneToOne`, etc.).
- Must be created via a **static `create(...)` method**:
  - Initializes fields
  - Sets `id` via `IDGenerator.nextSnowFlakeID()`
- **Entity operations are only allowed inside its own Aggregate.**
  - No direct cross‑aggregate Entity manipulation.

**Example:**

```java
@Entity
@Table(name = "product_item")
public class ProductItemEntity extends AbstractEntity<Long> {

    private String name;
    private String code;
    private Long productId;
    private String description;
    private Boolean isNecessary;

    public static ProductItemEntity create(String name,
                                           String code,
                                           Long productId,
                                           String description,
                                           Boolean isNecessary) {
        ProductItemEntity entity = new ProductItemEntity();
        entity.id = IDGenerator.nextSnowFlakeID();
        entity.name = name;
        entity.code = code;
        entity.productId = productId;
        entity.description = description;
        entity.isNecessary = isNecessary;
        return entity;
    }
}
```

---

### 4.3 VO (Value Object, `*VO`)

**Naming:** `*VO`, e.g. `ProductItemVO`, `PriceVersionVO`

**Responsibilities:**

- Encapsulate a domain concept **without identity**
- Immutable representation of values
- Serve as **parameters** to AggregateRoot methods and as **cross‑layer / cross‑aggregate contracts**

**Critical rules:**

- **Aggregate methods should accept VO or primitive types, not Entity instances.**
- **Cross‑aggregate interactions use VO** (or IDs) as input/output – never pass Entities across aggregates.
- Domain VO types are safe to be used by **upper layers**.

**Rules:**

- Typically annotated with Lombok `@Data` or `@Value`.
- Must **not** contain ID fields.
- Used as:
  - Parameters for aggregate methods
  - Return types for domain operations exposed to upper layers

**Example VO:**

```java
@Data
public class ProductItemVO {
    private String name;
    private String code;
    private String description;
    private Boolean isNecessary;
    private List<Long> parameterIds;
    private List<BillingPlanItemVO> billingPlanItems;
}
```

**Usage inside aggregate:**

```java
public ProductItemEntity addItem(ProductItemVO productItemVO) {
    ProductItemEntity itemEntity = ProductItemEntity.create(
        productItemVO.getName(),
        productItemVO.getCode(),
        this.id,
        productItemVO.getDescription(),
        productItemVO.getIsNecessary()
    );
    items.add(itemEntity);
    return itemEntity;
}
```

---

### 4.4 Domain Events (`*Event`)

**Responsibilities:**

- Represent important business occurrences
- Trigger side effects in **listeners** or other parts of the system

**Rules:**

- Event classes usually extend a base event class.
- Provide a **static `create(AggregateRoot aggregateRoot)` method**:
  - Unlike Entities, Events **do not generate their own IDs**.
  - They must accept the **corresponding AggregateRoot** and pass it to the base class constructor / event metadata.
- Event names should be in **past tense**:
  - `ProductCreatedEvent`, `ProductUpdatedEvent`

**Simplified example:**

```java
public class ProductCreatedEvent extends BaseDomainEvent {

    private final Long productId;

    private ProductCreatedEvent(ProductAgg aggregate) {
        super(aggregate);
        this.productId = aggregate.getId();
    }

    public static ProductCreatedEvent create(ProductAgg aggregate) {
        return new ProductCreatedEvent(aggregate);
    }

    public Long getProductId() {
        return productId;
    }
}
```

Aggregates publish events through `registerEvent(Event.create(this))`.

---

## 5. Repositories & Domain Services

### 5.1 Repository (`*Repository`)

**Naming:** `*Repository`, e.g. `ProductAggRepository`, `RegionAggRepository`

**Responsibilities:**

- Define persistence interfaces for aggregates
- Encapsulate query contracts

**Rules:**

- Defined in `domain/repository/`.
- Extend `JpaRepository<Aggregate, IdType>` and `QuerydslPredicateExecutor<Aggregate>` where appropriate.
- Favor **QueryDSL** for type‑safe dynamic queries.
- Only interfaces, no implementation code.
- May define custom `@Query` methods.

**Example:**

```java
public interface ProductAggRepository extends
    JpaRepository<ProductAgg, Long>,
    QuerydslPredicateExecutor<ProductAgg> {

    @Query("SELECT p FROM ProductAgg p JOIN p.items i WHERE i.id = :itemId")
    Optional<ProductAgg> findByItemId(@Param("itemId") Long itemId);
}
```

---

### 5.2 Domain Service (`*Service`)

**Naming:** `*Service`, e.g. `ProductService`, `RegionService`

**Responsibilities:**

- Encapsulate **cross‑aggregate** or **cross‑entity** business logic
- Provide helper methods for loading aggregates (`loadOrThrow`)
- Coordinate interactions between multiple aggregates

**Rules:**

- Defined in `domain/service/`.
- Annotated with `@Component`.
- Depend only on **repository interfaces** and domain types.
- Provide `loadOrThrow(...)` style methods:
  - Use `AssertUtils` and domain error codes, **not** `throw new Exception`.
- Handle cross‑aggregate operations at the **aggregate level** (via IDs / VO), never by passing Entities around.

**Example:**

```java
@Component
@AllArgsConstructor
public class ProductService {

    private final ProductAggRepository productAggRepository;

    @SuppressWarnings("squid:S3655")
    public ProductAgg loadOrThrow(Long id) {
        Optional<ProductAgg> opt = productAggRepository.findById(id);
        AssertUtils.isTrue(opt.isPresent(), ProductErrorCode.PRODUCT_NOT_FOUND, id);
        return opt.get();
    }

    @SuppressWarnings("squid:S3655")
    public ProductAgg loadByItemIdOrThrow(Long itemId) {
        Optional<ProductAgg> opt = productAggRepository.findByItemId(itemId);
        AssertUtils.isTrue(opt.isPresent(), ProductErrorCode.PRODUCT_ITEM_NOT_FOUND, itemId);
        return opt.get();
    }
}
```

---

## 6. Command / Query Handlers

### 6.1 CommandHandler (`*CommandHandler`)

**Naming:** `*CommandHandler`, e.g. `ProductCommandHandler`, `RegionCommandHandler`

**Responsibilities:**

- Handle **write operations** (Create / Update / Delete)
- Coordinate aggregates, services, and repositories
- Manage transactions

**Rules:**

- Implement `ICommandHandler` (or conform to its contract).
- Annotated with `@Service`.
- Handler methods must be annotated with:

```java
@Transactional(rollbackFor = Exception.class)
```

- Typical signature: `public ResultType handle(SomeCommand command)`.
- Include private `validateCommand(...)` methods for command validation.

---

### 6.2 QueryHandler (`*QueryHandler`)

**Naming:** `*QueryHandler`, e.g. `ProductQueryHandler`, `RegionQueryHandler`

**Responsibilities:**

- Handle **read operations**.
- Use QueryDSL or repository methods to build queries.
- Return domain objects or response DTOs (via converters).

**Rules:**

- Annotated with `@Service`.
- No transaction required for pure reads (unless explicitly needed).
- Prefer QueryDSL `BooleanExpression` for dynamic criteria.

**Example:**

```java
@Service
@RequiredArgsConstructor
public class ProductQueryHandler {

    private final ProductAggRepository productAggRepository;
    private final ProductService productService;

    public Page<ProductAgg> handle(PageProductQuery query) {
        QProductAgg qProduct = QProductAgg.productAgg;
        BooleanExpression predicate = qProduct.isNotNull();

        if (query.getName() != null && !query.getName().trim().isEmpty()) {
            predicate = predicate.and(qProduct.name.like("%" + query.getName().trim() + "%"));
        }

        return productAggRepository.findAll(predicate, query.getPageable());
    }

    public ProductAgg detail(Long id) {
        return productService.loadOrThrow(id);
    }
}
```

---

## 7. Converters & Controllers

### 7.1 Converters (`*Converter`)

**Naming:** `*Converter`, e.g.:

- `CreateProductCommandRequestToCreateProductCommandConverter`
- `ProductAggToProductResponseConverter`

**Responsibilities:**

- Convert between:
  - **Request DTO** ↔ **Command / Query**
  - **Aggregate / VO** ↔ **Response DTO**

**Rules:**

- Implemented using **MapStruct**.
- Annotated with `@Mapper`.
- Expose `INSTANCE`:

```java
@Mapper
public interface ProductAggToProductResponseConverter {
    ProductAggToProductResponseConverter INSTANCE =
        Mappers.getMapper(ProductAggToProductResponseConverter.class);

    ProductResponse toResponse(ProductAgg productAgg);
}
```

---

### 7.2 Controllers (`*Controller`)

**Naming:** `*Controller`, e.g. `AdminProductController`, `AdminProductQueryController`

**Responsibilities:**

- Receive HTTP requests
- Convert requests to Commands/Queries using MapStruct converters
- Call **Application** handlers
- Convert results to responses

**Rules:**

- Annotated with `@RestController` and `@RequestMapping`.
- Use `@RequiredArgsConstructor` for injection.
- Use `@Valid` when applicable.
- Must not contain business logic.

**Minimal example (end‑to‑end):**

```java
@RestController
@RequestMapping("/admin/product-catalog/product")
@RequiredArgsConstructor
public class AdminProductController {

    private final ProductCommandHandler productCommandHandler;

    @PostMapping("/create-product")
    public Result<String> createProduct(@Valid @RequestBody CreateProductCommandRequest request) {
        // Adapter → Command
        CreateProductCommand command = CreateProductCommandConverter.INSTANCE.toCommand(request);

        // Application
        String result = productCommandHandler.handle(command);

        // Response
        return Result.ok(result);
    }
}
```

---

## 8. Data Flow Examples

### 8.1 Create Product Flow

```text
1. Controller receives HTTP request:
   CreateProductCommandRequest (Adapter layer)

2. MapStruct converter:
   CreateProductCommandRequest → CreateProductCommand (Application layer)

3. CommandHandler:
   CreateProductCommand → ProductAgg.create(...) → ProductAggRepository.save(...)

4. AggregateRoot:
   ProductAgg.create(...) → validateRequiredFields() → registerEvent(ProductCreatedEvent.create(this))

5. Response:
   ProductAgg.getId() → String → Result<String>
```

### 8.2 Query Product Flow

```text
1. Controller receives HTTP request:
   QueryProductRequest → PageProductQuery (converter)

2. QueryHandler:
   PageProductQuery → BooleanExpression / Specification → ProductAggRepository.findAll(...)

3. Response:
   Page<ProductAgg> → Page<ProductResponse> (converter) → Result<PageData<ProductResponse>>
```

---

## 9. Naming Conventions

| Component Type   | Naming Rule         | Example                          |
|------------------|---------------------|----------------------------------|
| AggregateRoot    | `*Agg`             | `ProductAgg`, `RegionAgg`       |
| Entity           | `*Entity`          | `ProductItemEntity`             |
| Value Object     | `*VO`              | `ProductItemVO`, `PriceVersionVO` |
| Repository       | `*Repository`      | `ProductAggRepository`          |
| Domain Service   | `*Service`         | `ProductService`                |
| CommandHandler   | `*CommandHandler`  | `ProductCommandHandler`         |
| QueryHandler     | `*QueryHandler`    | `ProductQueryHandler`           |
| Command          | `*Command`         | `CreateProductCommand`          |
| Query            | `*Query`           | `PageProductQuery`              |
| Request DTO      | `*Request`         | `CreateProductCommandRequest`   |
| Response DTO     | `*Response`        | `ProductResponse`               |
| Converter        | `*Converter`       | `ProductAggToProductResponseConverter` |
| Controller       | `*Controller`      | `AdminProductController`        |
| Domain Event     | `*Event`           | `ProductCreatedEvent`           |
| Error Code       | `*ErrorCode`       | `ProductErrorCode`              |

---

## 10. Exception & Validation Best Practices

- **Never** throw raw exceptions like `throw new Exception(...)`.
- Always use `AssertUtils` with domain error codes, e.g.:
  - `AssertUtils.notNull(value, ProductErrorCode.SOME_ERROR);`
  - `AssertUtils.isTrue(condition, ProductErrorCode.SOME_ERROR, args...);`
- Domain exceptions and error codes are defined in `*ErrorCode` enumerations.
- Application layer catches domain exceptions and maps them to appropriate HTTP responses.
- Domain services `loadOrThrow(...)` should use `AssertUtils` instead of `Optional.orElseThrow()` with anonymous exceptions.

---

## 11. Checklist Before Submitting Code

When writing or reviewing code, ensure:

- [ ] Dependencies follow `Adapter → Application → Domain → Infrastructure` (no upward / cross‑layer shortcuts).
- [ ] **Entities are only manipulated inside their own Aggregate.**
- [ ] **Aggregates accept VO or primitive parameters, not Entity instances from other aggregates.**
- [ ] Aggregate roots extend `AggregateRoot<IdType>` and use static `create()` initializing `id` with `IDGenerator.nextSnowFlakeID`.
- [ ] Domain events provide `create(aggregateRoot)` and are registered via `registerEvent(...)`.
- [ ] Entities extend `AbstractEntity<IdType>` and use static `create()` for initialization.
- [ ] VO are used as input/output types for domain methods and do **not** contain IDs.
- [ ] Repositories extend `JpaRepository` and preferably `QuerydslPredicateExecutor`, and only define contracts.
- [ ] CommandHandlers use `@Transactional(rollbackFor = Exception.class)`.
- [ ] QueryHandlers are read‑only and prefer QueryDSL for dynamic queries.
- [ ] Controllers only convert and delegate; no business logic.
- [ ] Converters use MapStruct and keep Commands closer to Aggregate models than to raw web DTOs.
- [ ] All validation and error handling use `AssertUtils` with domain error codes.

---

## 12. Cross-Context Interaction (Interfaces Only)

When multiple **bounded contexts** (BCs) exist (e.g. product, billing, CRM, order), **any interaction between different contexts must go through explicit interfaces**, not through direct class or DB access.

**Hard rules:**

- **Do NOT** import another context’s:
  - AggregateRoots, Entities, Repositories, Controllers, or Infrastructure classes
- **Do NOT** call another context’s Spring Beans directly (except its published API interfaces)
- **Only** call other contexts through:
  - **API interfaces** with the suffix `*Api`
  - Their implementations with the **prefix** `Rpc*`

### 12.1 Naming & Structure

- Cross-context **interfaces**:
  - Name: `*Api`, e.g. `BillingApi`, `CustomerApi`, `PricingApi`
  - Package suggestion: `<context>.api` or `<context>.application.api`
  - Methods use **DTO/VO contracts**, never expose internal Aggregates/Entities

- Cross-context **implementations**:
  - Name: `Rpc*`, e.g. `RpcBillingApi`, `RpcCustomerApi`
  - Located in the **providing** context (often Adapter or Application layer)
  - Implement the `*Api` interface and delegate to that context’s handlers/services

**Example interface (provider contract):**

```java
public interface BillingApi {

    BillingSummaryDTO getBillingSummary(Long customerId);

    BillingChargeResultDTO charge(BillingChargeRequestDTO request);
}
```

**Example implementation in provider context:**

```java
@Component
@RequiredArgsConstructor
public class RpcBillingApi implements BillingApi {

    private final BillingCommandHandler billingCommandHandler;
    private final BillingQueryHandler billingQueryHandler;

    @Override
    public BillingSummaryDTO getBillingSummary(Long customerId) {
        BillingSummaryQuery query = new BillingSummaryQuery(customerId);
        BillingSummaryVO summaryVO = billingQueryHandler.handle(query);
        return BillingDTOConverter.INSTANCE.toDTO(summaryVO);
    }

    @Override
    public BillingChargeResultDTO charge(BillingChargeRequestDTO request) {
        BillingChargeCommand command =
            BillingDTOConverter.INSTANCE.toCommand(request);
        BillingChargeResultVO resultVO = billingCommandHandler.handle(command);
        return BillingDTOConverter.INSTANCE.toDTO(resultVO);
    }
}
```

**Example usage in consumer context:**

```java
@Component
@RequiredArgsConstructor
public class ProductPricingService {

    private final BillingApi billingApi; // use interface only

    public ProductPriceVO calculatePrice(Long productId, Long customerId) {
        BillingSummaryDTO summary = billingApi.getBillingSummary(customerId);
        BillingSummaryForProductVO billingVO =
            BillingForProductConverter.INSTANCE.toVO(summary);
        // local product pricing logic using local VO and ProductAgg ...
        return someProductPriceVO;
    }
}
```

### 12.2 Short System Rule (for generation)

When generating code that touches multiple contexts, always apply this rule:

> **Cross-context interactions must use `*Api` interfaces and `Rpc*` implementations as the only integration point.  
> Never import or call another context’s Aggregates, Entities, Repositories, or Controllers directly.  
> Use DTO/VO as parameters and results for all `*Api` methods.**

---
