# Dynamic Forms — implementation specification

## 1. Scope and Copilot instructions
Target .NET 10, EF Core, SQL Server and Angular. Phase 1: SQL-seeded schema configuration; phase 2: admin UI. Authentication and authorization already exist. Current scope is schema configuration and validation, not business data storage or approval workflow. Inspect the existing repository before generating code; reuse existing namespaces and types, avoid duplicate registrations, and preserve public contracts. Implement incrementally, build and test each step. Do not silently change JSON contracts or database migrations. This document contains a consolidated specification and reconstructed source code, not a verified build.

## 2. SQL persistence
SchemaDefinition: SchemaId INT IDENTITY primary key; SchemaName NVARCHAR(200) NOT NULL UNIQUE, immutable; CreatedAt DATETIME2(7) NOT NULL DEFAULT SYSUTCDATETIME(); CreatedBy NVARCHAR(100) NOT NULL.

SchemaVersion: SchemaVersionId INT IDENTITY primary key; SchemaId INT NOT NULL FK to SchemaDefinition (NO ACTION); VersionNumber INT NOT NULL CHECK > 0; SchemaJson NVARCHAR(MAX) NOT NULL CHECK ISJSON(SchemaJson)=1; IsPublished BIT NOT NULL DEFAULT 0; IsCurrent BIT NOT NULL DEFAULT 0; CreatedAt and CreatedBy as above; PublishedAt DATETIME2(7) NULL; PublishedBy NVARCHAR(100) NULL. Unique (SchemaId, VersionNumber). CHECK (IsCurrent=0 OR IsPublished=1). Unique filtered index on SchemaId WHERE IsCurrent=1. No circular FK or CurrentVersionId. At most one current version, not necessarily one.

EF entities: sealed SchemaDefinition with ICollection<SchemaVersion> Versions; sealed SchemaVersion with SchemaDefinition navigation and string SchemaJson. Map constraints, alternate keys, filtered index, defaults and NO ACTION using Fluent API. Generate sequential versions under a transaction with appropriate locking. Publish by clearing old current then marking new current within one transaction. Published JSON is immutable; protect direct SQL/bulk updates separately. No rowversion agreed yet.

## 3. Configuration model contracts
All properties below use get; init; unless stated otherwise. Use System.Text.Json; enum values serialized as strings via JsonStringEnumConverter<T>. Collections default to []; nullable properties default to null. Required means C# required, not business required.

```csharp
public sealed class SchemaConfiguration {
    public List<FieldDefinition> Fields { get; init; } = [];
}
[JsonConverter(typeof(JsonStringEnumConverter<FieldDataType>))]
public enum FieldDataType { String, Integer, Decimal, Boolean, Date, DateTime }
[JsonConverter(typeof(JsonStringEnumConverter<FieldControlType>))]
public enum FieldControlType { TextBox, TextArea, NumberInput, CheckBox,
    Toggle, Dropdown, RadioButton, DatePicker, DateTimePicker }
public sealed class FieldDefinition {
    public required string FieldId { get; init; }
    public required string Key { get; init; }
    public required string Label { get; init; }
    public required FieldDataType DataType { get; init; }
    public JsonElement? DefaultValue { get; init; }
    public FieldUiConfiguration Ui { get; init; } = new();
    public List<ValidatorDefinition> Validators { get; init; } = [];
    public ConditionDefinition? VisibilityCondition { get; init; }
    public ConditionDefinition? ReadOnlyCondition { get; init; }
    public OptionsSourceDefinition? OptionsSource { get; init; }
}
public sealed class FieldUiConfiguration {
    public FieldControlType ControlType { get; init; } = FieldControlType.TextBox;
    public string? Placeholder { get; init; }
    public string? HelpText { get; init; }
    public int DisplayOrder { get; init; }
    public bool IsVisible { get; init; } = true;
    public bool IsReadOnly { get; init; }
    public Dictionary<string, JsonElement> Properties { get; init; } = [];
}
public sealed class ValidatorDefinition {
    public required string ValidatorKey { get; init; }
    public string? ErrorMessage { get; init; }
    public Dictionary<string, JsonElement> Parameters { get; init; } = [];
    public ConditionDefinition? Condition { get; init; }
}
[JsonConverter(typeof(JsonStringEnumConverter<LogicalOperator>))]
public enum LogicalOperator { And, Or }
[JsonConverter(typeof(JsonStringEnumConverter<ComparisonOperator>))]
public enum ComparisonOperator { Equal, NotEqual, GreaterThan,
    GreaterThanOrEqual, LessThan, LessThanOrEqual, Contains, In, NotIn,
    IsNull, IsNotNull }
public sealed class ConditionDefinition {
    public LogicalOperator Operator { get; init; } = LogicalOperator.And;
    public List<ConditionRule> Rules { get; init; } = [];
    public List<ConditionDefinition> Groups { get; init; } = [];
}
public sealed class ConditionRule {
    public required string FieldId { get; init; }
    public string? MetadataKey { get; init; }
    public required ComparisonOperator Operator { get; init; }
    public JsonElement? Value { get; init; }
}
[JsonConverter(typeof(JsonStringEnumConverter<OptionsSourceType>))]
public enum OptionsSourceType { Static, Lookup }
public sealed class OptionsSourceDefinition {
    public required OptionsSourceType SourceType { get; init; }
    public List<OptionDefinition> StaticOptions { get; init; } = [];
    public string? LookupKey { get; init; }
    public Dictionary<string, JsonElement> Parameters { get; init; } = [];
}
public sealed class OptionDefinition {
    public required JsonElement Value { get; init; }
    public required string Label { get; init; }
    public Dictionary<string, JsonElement> Metadata { get; init; } = [];
}
```

## 4. Registry metadata and contracts
UiControlDefinition: required FieldControlType ControlType; required string DisplayName; required IReadOnlyCollection<FieldDataType> SupportedDataTypes; bool RequiresOptionsSource; IReadOnlyCollection<UiPropertyDefinition> SupportedProperties = [].

UiPropertyDefinition: required string Key, DisplayName; required FieldDataType DataType; JsonElement? DefaultValue; bool IsRequired; IReadOnlyCollection<ValidatorDefinition> Validators = [].

ValidatorDescriptor: required string Key, DisplayName; string? Description; required IReadOnlyCollection<FieldDataType> SupportedDataTypes; IReadOnlyCollection<ValidatorParameterDefinition> Parameters = []; string? DefaultErrorMessage.

ValidatorParameterDefinition: required string Key, DisplayName; FieldDataType? DataType; bool UseFieldDataType; bool IsRequired = true; JsonElement? DefaultValue. Exactly one of explicit DataType or UseFieldDataType=true must be specified.

IUiControlRegistry: GetAll(), Get(FieldControlType), TryGet(FieldControlType, out UiControlDefinition?), GetByDataType(FieldDataType), IsSupported(FieldControlType, FieldDataType). Return descriptors or read-only collections. Registry maintained in C#, not SQL. Control definitions:

- TextBox: String; no extra properties.
- TextArea: String; rows Integer default 3, minValue 1, maxValue 20.
- NumberInput: Integer, Decimal; step deferred.
- Dropdown: all six types; requires options; searchable Boolean default true; clearable Boolean default false.
- CheckBox and Toggle: Boolean; no extra properties.
- RadioButton: String, Integer, Boolean; requires options.
- DatePicker: Date; displayFormat String default dd/MM/yyyy.
- DateTimePicker: DateTime; displayFormat String default dd/MM/yyyy HH:mm.

Angular layout fixed at two columns; responsive single column is a suggested implementation. No ColumnSpan.

## 5. Datatype validation
```csharp
public interface IDataTypeValidator {
    bool IsValid(JsonElement value, FieldDataType dataType, bool allowNull = false);
}
public sealed record SchemaValidationError(string Path, string Code, string Message);
```
DataTypeValidator: reject Undefined; Null allowed only when allowNull; reject unknown enum values. String requires JSON String (empty allowed); Integer requires Number and TryGetInt64; Decimal requires Number and TryGetDecimal; Boolean requires True or False. Date requires exact yyyy-MM-dd using DateOnly.TryParseExact and invariant culture. DateTime requires ISO date/time with seconds, optional 1-7 fractional digits and explicit Z or +/-HH:mm, then TryGetDateTimeOffset. No implicit conversions. Required is separate. JavaScript safe integer and decimal precision limits need a future transport decision; TryGetDecimal can round excess precision.

## 6. Validator strategy architecture
```csharp
public interface IFieldValidator {
    ValidatorDescriptor Descriptor { get; }
    IReadOnlyList<SchemaValidationError> ValidateConfiguration(
        ValidatorExecutionContext context, string path);
    string? ValidateValue(JsonElement value, ValidatorExecutionContext context);
}
public sealed class ValidatorExecutionContext {
    public required FieldDataType FieldDataType { get; init; }
    public required IReadOnlyDictionary<string, JsonElement> Parameters { get; init; }
    public string? ErrorMessage { get; init; }
    public JsonElement GetParameter(string key) => Parameters[key];
}
public interface IValidatorConfigurationValidator {
    IReadOnlyList<SchemaValidationError> Validate(ValidatorDefinition validator,
        FieldDataType fieldDataType, string path);
}
public interface IValidatorExecutor {
    string? Validate(JsonElement value, FieldDataType fieldDataType,
        ValidatorDefinition configuration);
}
```
IValidatorRegistry exposes GetAll(), Get(string), TryGet(string, out ValidatorDescriptor?), GetByDataType(FieldDataType), IsSupported(string, FieldDataType), GetValidator(string), TryGetValidator(string, out IFieldValidator?). TryGet methods use NotNullWhen(true). Registry constructor receives IEnumerable<IFieldValidator>; build FrozenDictionary keyed by Descriptor.Key with OrdinalIgnoreCase. Reject duplicate keys. Each strategy owns its descriptor; remove previous BuildDefinitions. No central validator-specific switch. Metadata API exposes descriptors only, not executable objects.

ValidatorContextFactory.Create(configuration, descriptor, fieldDataType): copy parameters using Ordinal key comparer; fill omitted defaults with TryAdd; freeze dictionary; preserve custom error message. Do not mutate original schema. Configuration validation and runtime must use same resolved values.

ValidatorConfigurationValidator algorithm: reject blank key (VALIDATOR_KEY_REQUIRED); unknown key (UNKNOWN_VALIDATOR); unsupported field type (UNSUPPORTED_DATA_TYPE); null parameters (INVALID_PARAMETERS); unknown parameter keys (UNKNOWN_PARAMETER); missing required parameter without default (REQUIRED_PARAMETER_MISSING); invalid parameter datatype (INVALID_PARAMETER_TYPE). Resolve parameter datatype from descriptor. Only if structural checks pass, create context and invoke strategy.ValidateConfiguration. Invalid descriptor is a programming error. Condition validation deferred to schema-level service.

ValidatorExecutor resolves strategy and context and invokes ValidateValue. It is a low-level service: caller must validate configuration, value datatype and condition applicability first. Return null on success; otherwise custom ErrorMessage or strategy fallback. No business data storage in this phase.

## 7. Ten validator implementations
Each class implements IFieldValidator; use descriptor keys exactly as listed. Parameters required, no defaults. Non-required validators skip Null and Undefined. Empty string is still subject to string validators. Numeric/date bounds inclusive. All return [] for valid configuration. Each class should have independent unit tests.

- RequiredValidator (required): all types, no parameters. Fail null, undefined, empty or whitespace string. False and zero pass.
- MinLengthValidator (minLength) and MaxLengthValidator (maxLength): String; value Integer, range 0..Int32.MaxValue. Compare string.Length (UTF-16 code units) with inclusive boundary. Reject invalid configuration with INVALID_MIN_LENGTH or INVALID_MAX_LENGTH.
- RegexValidator (regex): String; pattern String. Compile .NET Regex with CultureInvariant and 100 ms match timeout; catch ArgumentException as INVALID_REGEX_PATTERN. Execute Regex.IsMatch, catch RegexMatchTimeoutException and fail safely. Regex matches substring unless pattern anchored. Angular regex may differ.
- MinValueValidator (minValue) and MaxValueValidator (maxValue): Integer or Decimal; value uses field datatype. Compare GetInt64 or GetDecimal. Negative bounds allowed. No extra individual configuration checks.
- PrecisionValidator (precision): Decimal; value Integer 1..29; INVALID_PRECISION otherwise. Compare normalized total digit count.
- ScaleValidator (scale): Decimal; value Integer 0..28; INVALID_SCALE otherwise. Compare normalized fractional digit count.
- MinDateValidator (minDate) and MaxDateValidator (maxDate): Date or DateTime; value uses field datatype. DateOnly.ParseExact with invariant culture; DateTimeOffset compares actual instants. No extra individual configuration checks.

DecimalDigitHelper.GetDigits(decimal): format Math.Abs(value) using invariant culture and format 0.############################; split on decimal point; integer digits = integer part without leading zeros; scale = fractional length; precision = Max(1, integer digits + scale). Trailing fractional zeros ignored. Example 0.0012 gives precision 4, scale 4; 123.4500 gives 5,2. Independent precision and scale checks are not equivalent to SQL DECIMAL(p,s); if storage requires exact fit also enforce integerDigits <= p-s. Cross-validator checks must respect conditions.

## 8. UI configuration validation (latest implementation)
```csharp
public interface IUiConfigurationValidator {
    IReadOnlyList<SchemaValidationError> Validate(FieldUiConfiguration configuration,
        FieldDataType fieldDataType, string path);
}
```
UiConfigurationValidator constructor injects IUiControlRegistry, IDataTypeValidator, IValidatorConfigurationValidator, IValidatorExecutor. Algorithm:
1. TryGet control; if unknown return UNKNOWN_UI_CONTROL at path.controlType. If datatype incompatible return INCOMPATIBLE_UI_CONTROL.
2. DisplayOrder must be >=0; otherwise INVALID_DISPLAY_ORDER at path.displayOrder.
3. Reject null Properties (INVALID_UI_PROPERTIES). Build supported property dictionary using Ordinal keys. Reject unknown keys with UNKNOWN_UI_PROPERTY at path.properties.KEY.
4. For every supported property resolve explicit value or descriptor default. If absent and required, REQUIRED_UI_PROPERTY_MISSING; if optional and no default, skip. Explicit null fails datatype validation. Validate using property datatype, NOT business field datatype. INVALID_UI_PROPERTY_TYPE on failure.
5. For each property validator: reject non-null Condition as invalid developer registry configuration (throw InvalidOperationException). Call IValidatorConfigurationValidator.Validate with property datatype. If errors exist, throw InvalidOperationException (developer error). Otherwise invoke IValidatorExecutor.Validate with resolved property value; non-null error message becomes UI_PROPERTY_VALIDATION_FAILED at property path.
6. Return all accumulated errors. Do not mutate configuration or materialize defaults here. OptionsSource belongs to FieldDefinition; check RequiresOptionsSource in field-level service.

Example: String TextArea with rows=25 fails UI_PROPERTY_VALIDATION_FAILED, message Maximum allowed value is 20. rows="5" fails datatype; rows omitted uses 3; columns=10 fails unknown property. Boolean CheckBox on Decimal fails incompatible control.

## 9. Dependency injection and organization
Use AddDynamicFormValidation(this IServiceCollection services) extension. Register IDataTypeValidator/DataTypeValidator, all ten IFieldValidator implementations individually, IValidatorRegistry/ValidatorRegistry, IUiControlRegistry/UiControlRegistry, IValidatorConfigurationValidator/ValidatorConfigurationValidator, IValidatorExecutor/ValidatorExecutor, IUiConfigurationValidator/UiConfigurationValidator as singletons. Program.cs calls builder.Services.AddDynamicFormValidation() once. Avoid duplicate registrations. Strategies must be stateless and thread-safe. Suggested folders: Validation/Abstractions, Models, Validators, Services, Helpers. Existing project layout takes precedence.

## 10. Pending work and implementation order
Next: IConditionConfigurationValidator and ConditionConfigurationValidator. Validate references to FieldId, metadata keys and operand types, logical groups and comparison operator compatibility. In/NotIn need array operands; null operators need no operand. Establish recursion limits and dependency-cycle policy. Metadata comes from selected lookup options; backend resolves it independently. Do not trust client-supplied metadata.

Then options-source validation and lookup provider registry. Static options inline; lookup key maps to trusted registered provider, not raw SQL or credentials. Values must match field datatype; labels strings. Define lookup parameter contracts and metadata types. Validate allowed values at runtime. External service is a lookup provider, not a separate source type.

Then FieldConfigurationValidator and root SchemaConfigurationValidator: validate field IDs/keys uniqueness, required labels, defaults, UI, validators, options, conditions; cross-validator min/max and scale/precision consistency only when applicable together. Enforce required options source. Decide duplicate display order policy. Root schema validation gates publication.

Then runtime condition evaluator, effective UI property resolver, business value validation pipeline and Angular renderer/metadata API. Validate all registry descriptors at startup and make nested collections deeply immutable. Resolve null object/collection handling and duplicate JSON keys at deserialization. Decide schema compatibility and versioning of validator semantics before changing published behavior.

Later business scope: independently configured product sections (up to ten), each with multiple authorized editors and two or three approval levels. Independent activation; preserve active revision while pending edits exist. Reset approvals only upon resubmission; rejection returns to creator/editor. Do not implement these now.

## 11. Acceptance tests and Copilot handoff
Build with .NET 10 and run tests after each implementation. Cover all six datatype mappings, invalid JSON kinds, null/undefined, numeric overflow, invalid dates/timezones, unknown validators/parameters, default resolution, negative lengths, invalid regex and timeout, inclusive bounds, false/zero required behavior, precision/scale edge cases, duplicate registry keys, UI rows range/type/default and unknown properties. Verify DI resolution and that adding a new strategy requires no common service changes. Test SQL constraints and atomic publication separately.

Suggested prompt: Read this specification and inspect the existing solution. Identify which contracts and implementations already exist, list discrepancies, then implement only the next missing component with unit tests. Preserve agreed names and JSON shapes. Do not implement approvals or business storage yet. Ask before changing architectural decisions. Report build/test results and remaining issues.

Status: implementation designs and code snippets were supplied in chat through UiConfigurationValidator. Repository contents, compilation and tests have not been verified. The source appendix below reconstructs the complete implementation through UI configuration validation. Pending components are intentionally not implemented. Namespaces and project references must be aligned with the repository. Code is not compiled here.

## 12. Source appendix

The model and interface code in sections 3, 5, 6 and 8 is part of this source set; do not duplicate it. The following blocks supply the remaining implementations. Use one type per file if preferred. Shared imports (global usings or per-file):

```csharp
global using System;
global using System.Collections.Generic;
global using System.Linq;
global using System.Text.Json;
global using System.Text.Json.Serialization;
global using System.Globalization;
global using System.Text.RegularExpressions;
global using System.Collections.Frozen;
global using System.Diagnostics.CodeAnalysis;
global using Microsoft.Extensions.DependencyInjection;
```

Reconstruction choices: compact primary constructors and shared registry helpers; display names and some fallback error text are simplified. Unknown enum values are rejected even for null. Preserve repository-specific wording if already implemented. SQL DDL and EF mappings are alternatives for provisioning; do not apply both blindly. Publication service, immutability enforcement, tests and pending validators for options/conditions are not implemented.

### SQL schema

```sql
CREATE TABLE dbo.SchemaDefinition (
 SchemaId INT IDENTITY PRIMARY KEY,
 SchemaName NVARCHAR(200) NOT NULL UNIQUE,
 CreatedAt DATETIME2(7) NOT NULL DEFAULT SYSUTCDATETIME(),
 CreatedBy NVARCHAR(100) NOT NULL
);
CREATE TABLE dbo.SchemaVersion (
 SchemaVersionId INT IDENTITY PRIMARY KEY,
 SchemaId INT NOT NULL REFERENCES dbo.SchemaDefinition(SchemaId),
 VersionNumber INT NOT NULL CHECK (VersionNumber > 0),
 SchemaJson NVARCHAR(MAX) NOT NULL CHECK (ISJSON(SchemaJson)=1),
 IsPublished BIT NOT NULL DEFAULT 0,
 IsCurrent BIT NOT NULL DEFAULT 0,
 CreatedAt DATETIME2(7) NOT NULL DEFAULT SYSUTCDATETIME(),
 CreatedBy NVARCHAR(100) NOT NULL,
 PublishedAt DATETIME2(7) NULL, PublishedBy NVARCHAR(100) NULL,
 UNIQUE(SchemaId, VersionNumber), CHECK (IsCurrent=0 OR IsPublished=1)
);
CREATE UNIQUE INDEX UX_SchemaVersion_IsCurrent ON dbo.SchemaVersion(SchemaId) WHERE IsCurrent=1;
```

### Entities and EF mappings

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
public sealed class SchemaDefinition {
 public int SchemaId {get;set;}
 public string SchemaName {get;set;} = null!;
 public DateTime CreatedAt {get;set;}
 public string CreatedBy {get;set;} = null!;
 public ICollection<SchemaVersion> Versions {get;set;} = [];
}
public sealed class SchemaVersion {
 public int SchemaVersionId {get;set;}
 public int SchemaId {get;set;}
 public int VersionNumber {get;set;}
 public string SchemaJson {get;set;} = null!;
 public bool IsPublished {get;set;}
 public bool IsCurrent {get;set;}
 public DateTime CreatedAt {get;set;}
 public string CreatedBy {get;set;} = null!;
 public DateTime? PublishedAt {get;set;}
 public string? PublishedBy {get;set;}
 public SchemaDefinition SchemaDefinition {get;set;} = null!;
}
public sealed class SchemaDefinitionConfiguration : IEntityTypeConfiguration<SchemaDefinition> {
 public void Configure(EntityTypeBuilder<SchemaDefinition> b) {
  b.ToTable("SchemaDefinition", "dbo"); b.HasKey(x=>x.SchemaId);
  b.Property(x=>x.SchemaId).UseIdentityColumn();
  b.Property(x=>x.SchemaName).HasMaxLength(200).IsRequired(); b.HasAlternateKey(x=>x.SchemaName);
  b.Property(x=>x.CreatedAt).HasColumnType("datetime2(7)").HasDefaultValueSql("SYSUTCDATETIME()");
  b.Property(x=>x.CreatedBy).HasMaxLength(100).IsRequired();
 }
}
public sealed class SchemaVersionConfiguration : IEntityTypeConfiguration<SchemaVersion> {
 public void Configure(EntityTypeBuilder<SchemaVersion> b) {
  b.ToTable("SchemaVersion", "dbo", t=>{
   t.HasCheckConstraint("CK_SchemaVersion_Number", "VersionNumber > 0");
   t.HasCheckConstraint("CK_SchemaVersion_Json", "ISJSON(SchemaJson)=1");
   t.HasCheckConstraint("CK_SchemaVersion_Current", "IsCurrent=0 OR IsPublished=1");
  });
  b.HasKey(x=>x.SchemaVersionId); b.Property(x=>x.SchemaVersionId).UseIdentityColumn();
  b.HasAlternateKey(x=>new {x.SchemaId,x.VersionNumber});
  b.HasIndex(x=>x.SchemaId).IsUnique().HasFilter("[IsCurrent]=1").HasDatabaseName("UX_SchemaVersion_IsCurrent");
  b.HasOne(x=>x.SchemaDefinition).WithMany(x=>x.Versions).HasForeignKey(x=>x.SchemaId).OnDelete(DeleteBehavior.NoAction);
  b.Property(x=>x.SchemaJson).HasColumnType("nvarchar(max)").IsRequired();
  b.Property(x=>x.IsPublished).HasDefaultValue(false); b.Property(x=>x.IsCurrent).HasDefaultValue(false);
  b.Property(x=>x.CreatedAt).HasColumnType("datetime2(7)").HasDefaultValueSql("SYSUTCDATETIME()");
  b.Property(x=>x.CreatedBy).HasMaxLength(100).IsRequired();
  b.Property(x=>x.PublishedAt).HasColumnType("datetime2(7)"); b.Property(x=>x.PublishedBy).HasMaxLength(100);
 }
}
```

### UiControlDefinition.cs

```csharp
public sealed class UiControlDefinition {
 public required FieldControlType ControlType {get;init;}
 public required string DisplayName {get;init;}
 public required IReadOnlyCollection<FieldDataType> SupportedDataTypes {get;init;}
 public bool RequiresOptionsSource {get;init;}
 public IReadOnlyCollection<UiPropertyDefinition> SupportedProperties {get;init;} = [];
}
```

### UiPropertyDefinition.cs

```csharp
public sealed class UiPropertyDefinition {
 public required string Key {get;init;}
 public required string DisplayName {get;init;}
 public required FieldDataType DataType {get;init;}
 public JsonElement? DefaultValue {get;init;}
 public bool IsRequired {get;init;}
 public IReadOnlyCollection<ValidatorDefinition> Validators {get;init;} = [];
}
```

### ValidatorDescriptor.cs

```csharp
public sealed class ValidatorDescriptor {
 public required string Key {get;init;}
 public required string DisplayName {get;init;}
 public string? Description {get;init;}
 public required IReadOnlyCollection<FieldDataType> SupportedDataTypes {get;init;}
 public IReadOnlyCollection<ValidatorParameterDefinition> Parameters {get;init;} = [];
 public string? DefaultErrorMessage {get;init;}
}
```

### ValidatorParameterDefinition.cs

```csharp
public sealed class ValidatorParameterDefinition {
 public required string Key {get;init;}
 public required string DisplayName {get;init;}
 public FieldDataType? DataType {get;init;}
 public bool UseFieldDataType {get;init;}
 public bool IsRequired {get;init;} = true;
 public JsonElement? DefaultValue {get;init;}
}
```

### DataTypeValidator.cs

```csharp
public sealed class DataTypeValidator : IDataTypeValidator {
 public bool IsValid(JsonElement value, FieldDataType dataType, bool allowNull=false) {
  if (!Enum.IsDefined(dataType) || value.ValueKind==JsonValueKind.Undefined) return false;
  if (value.ValueKind==JsonValueKind.Null) return allowNull;
  return dataType switch {
   FieldDataType.String => value.ValueKind==JsonValueKind.String,
   FieldDataType.Integer => value.ValueKind==JsonValueKind.Number && value.TryGetInt64(out _),
   FieldDataType.Decimal => value.ValueKind==JsonValueKind.Number && value.TryGetDecimal(out _),
   FieldDataType.Boolean => value.ValueKind is JsonValueKind.True or JsonValueKind.False,
   FieldDataType.Date => value.ValueKind==JsonValueKind.String && DateOnly.TryParseExact(value.GetString(),"yyyy-MM-dd",CultureInfo.InvariantCulture,DateTimeStyles.None,out _),
   FieldDataType.DateTime => value.ValueKind==JsonValueKind.String && Regex.IsMatch(value.GetString()!, @"^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(?:\.\d{1,7})?(?:Z|[+-]\d{2}:\d{2})\z",RegexOptions.CultureInvariant,TimeSpan.FromMilliseconds(100)) && value.TryGetDateTimeOffset(out _),
   _ => false
  };
 }
}
```

### Registry contracts and implementation

```csharp
public interface IValidatorRegistry {
 IReadOnlyCollection<ValidatorDescriptor> GetAll();
 ValidatorDescriptor Get(string key);
 bool TryGet(string key,[NotNullWhen(true)] out ValidatorDescriptor? descriptor);
 IReadOnlyCollection<ValidatorDescriptor> GetByDataType(FieldDataType dataType);
 bool IsSupported(string key,FieldDataType dataType);
 IFieldValidator GetValidator(string key);
 bool TryGetValidator(string key,[NotNullWhen(true)] out IFieldValidator? validator);
}
public sealed class ValidatorRegistry : IValidatorRegistry {
 private readonly FrozenDictionary<string,IFieldValidator> _validators;
 public ValidatorRegistry(IEnumerable<IFieldValidator> validators) => _validators=validators.ToFrozenDictionary(x=>x.Descriptor.Key,StringComparer.OrdinalIgnoreCase);
 public IReadOnlyCollection<ValidatorDescriptor> GetAll()=>_validators.Values.Select(x=>x.Descriptor).ToArray();
 public ValidatorDescriptor Get(string key)=>GetValidator(key).Descriptor;
 public bool TryGet(string key,[NotNullWhen(true)] out ValidatorDescriptor? descriptor) {
  descriptor=TryGetValidator(key,out var v)?v.Descriptor:null; return descriptor is not null;
 }
 public IReadOnlyCollection<ValidatorDescriptor> GetByDataType(FieldDataType dataType)=>GetAll().Where(x=>x.SupportedDataTypes.Contains(dataType)).ToArray();
 public bool IsSupported(string key,FieldDataType dataType)=>TryGet(key,out var d)&&d.SupportedDataTypes.Contains(dataType);
 public IFieldValidator GetValidator(string key)=>_validators[key];
 public bool TryGetValidator(string key,[NotNullWhen(true)] out IFieldValidator? validator)=>_validators.TryGetValue(key,out validator);
}
public interface IUiControlRegistry {
 IReadOnlyCollection<UiControlDefinition> GetAll();
 UiControlDefinition Get(FieldControlType type);
 bool TryGet(FieldControlType type,[NotNullWhen(true)] out UiControlDefinition? definition);
 IReadOnlyCollection<UiControlDefinition> GetByDataType(FieldDataType dataType);
 bool IsSupported(FieldControlType type,FieldDataType dataType);
}
public sealed class UiControlRegistry : IUiControlRegistry {
 private readonly FrozenDictionary<FieldControlType,UiControlDefinition> _controls=BuildDefinitions().ToFrozenDictionary(x=>x.ControlType);
 public IReadOnlyCollection<UiControlDefinition> GetAll()=>_controls.Values;
 public UiControlDefinition Get(FieldControlType type)=>_controls[type];
 public bool TryGet(FieldControlType type,[NotNullWhen(true)] out UiControlDefinition? definition)=>_controls.TryGetValue(type,out definition);
 public IReadOnlyCollection<UiControlDefinition> GetByDataType(FieldDataType dataType)=>GetAll().Where(x=>x.SupportedDataTypes.Contains(dataType)).ToArray();
 public bool IsSupported(FieldControlType type,FieldDataType dataType)=>TryGet(type,out var d)&&d.SupportedDataTypes.Contains(dataType);
 private static UiControlDefinition Control(FieldControlType type,FieldDataType[] types,bool options=false,params UiPropertyDefinition[] props)=>new(){ControlType=type,DisplayName=type.ToString(),SupportedDataTypes=types,RequiresOptionsSource=options,SupportedProperties=props};
 private static UiPropertyDefinition Prop(string key,FieldDataType type,object value,params ValidatorDefinition[] rules)=>new(){Key=key,DisplayName=key,DataType=type,DefaultValue=JsonSerializer.SerializeToElement(value),Validators=rules};
 private static ValidatorDefinition Rule(string key,int value)=>new(){ValidatorKey=key,Parameters=new(){["value"]=JsonSerializer.SerializeToElement(value)}};
 private static IEnumerable<UiControlDefinition> BuildDefinitions(){
  yield return Control(FieldControlType.TextBox,[FieldDataType.String]);
  yield return Control(FieldControlType.TextArea,[FieldDataType.String],false,Prop("rows",FieldDataType.Integer,3,Rule("minValue",1),Rule("maxValue",20)));
  yield return Control(FieldControlType.NumberInput,[FieldDataType.Integer,FieldDataType.Decimal]);
  yield return Control(FieldControlType.Dropdown,Enum.GetValues<FieldDataType>(),true,Prop("searchable",FieldDataType.Boolean,true),Prop("clearable",FieldDataType.Boolean,false));
  yield return Control(FieldControlType.CheckBox,[FieldDataType.Boolean]);
  yield return Control(FieldControlType.Toggle,[FieldDataType.Boolean]);
  yield return Control(FieldControlType.RadioButton,[FieldDataType.String,FieldDataType.Integer,FieldDataType.Boolean],true);
  yield return Control(FieldControlType.DatePicker,[FieldDataType.Date],false,Prop("displayFormat",FieldDataType.String,"dd/MM/yyyy"));
  yield return Control(FieldControlType.DateTimePicker,[FieldDataType.DateTime],false,Prop("displayFormat",FieldDataType.String,"dd/MM/yyyy HH:mm"));
 }
}
```

### Context factory and executor

```csharp
public static class ValidatorContextFactory {
 public static ValidatorExecutionContext Create(ValidatorDefinition configuration,ValidatorDescriptor descriptor,FieldDataType fieldDataType){
  var parameters=new Dictionary<string,JsonElement>(configuration.Parameters,StringComparer.Ordinal);
  foreach(var p in descriptor.Parameters) if(p.DefaultValue.HasValue) parameters.TryAdd(p.Key,p.DefaultValue.Value);
  return new(){FieldDataType=fieldDataType,Parameters=parameters.ToFrozenDictionary(StringComparer.Ordinal),ErrorMessage=configuration.ErrorMessage};
 }
}
public sealed class ValidatorExecutor(IValidatorRegistry registry) : IValidatorExecutor {
 public string? Validate(JsonElement value,FieldDataType fieldDataType,ValidatorDefinition configuration){
  var validator=registry.GetValidator(configuration.ValidatorKey);
  return validator.ValidateValue(value,ValidatorContextFactory.Create(configuration,validator.Descriptor,fieldDataType));
 }
}
```

### ValidatorConfigurationValidator.cs

```csharp
public sealed class ValidatorConfigurationValidator(IValidatorRegistry registry,IDataTypeValidator dataTypes) : IValidatorConfigurationValidator {
 public IReadOnlyList<SchemaValidationError> Validate(ValidatorDefinition validator,FieldDataType fieldDataType,string path){
  List<SchemaValidationError> errors=[];
  if(string.IsNullOrWhiteSpace(validator.ValidatorKey)) return [new($"{path}.validatorKey","VALIDATOR_KEY_REQUIRED","Validator key is required.")];
  if(!registry.TryGetValidator(validator.ValidatorKey,out var implementation)) return [new($"{path}.validatorKey","UNKNOWN_VALIDATOR",$"Validator '{validator.ValidatorKey}' is not registered.")];
  var d=implementation.Descriptor;
  if(!d.SupportedDataTypes.Contains(fieldDataType)) return [new($"{path}.validatorKey","UNSUPPORTED_DATA_TYPE",$"Validator '{d.Key}' does not support datatype '{fieldDataType}'.")];
  if(validator.Parameters is null) return [new($"{path}.parameters","INVALID_PARAMETERS","Parameters cannot be null.")];
  var supported=d.Parameters.ToDictionary(x=>x.Key,StringComparer.Ordinal);
  foreach(var key in validator.Parameters.Keys) if(!supported.ContainsKey(key)) errors.Add(new($"{path}.parameters.{key}","UNKNOWN_PARAMETER",$"Parameter '{key}' is not supported."));
  foreach(var p in d.Parameters){
   var pp=$"{path}.parameters.{p.Key}";
   if(!validator.Parameters.TryGetValue(p.Key,out var value)){
    if(p.DefaultValue.HasValue) value=p.DefaultValue.Value;
    else {if(p.IsRequired) errors.Add(new(pp,"REQUIRED_PARAMETER_MISSING",$"Parameter '{p.Key}' is required.")); continue;}
   }
   if(p.UseFieldDataType==p.DataType.HasValue) throw new InvalidOperationException($"Invalid registry parameter '{p.Key}'.");
   var type=p.UseFieldDataType?fieldDataType:p.DataType!.Value;
   if(!dataTypes.IsValid(value,type)) errors.Add(new(pp,"INVALID_PARAMETER_TYPE",$"Parameter '{p.Key}' must be of type '{type}'."));
  }
  if(errors.Count==0) errors.AddRange(implementation.ValidateConfiguration(ValidatorContextFactory.Create(validator,d,fieldDataType),path));
  return errors;
 }
}
```

### DecimalDigitHelper.cs

```csharp
public static class DecimalDigitHelper {
 public static (int Precision,int Scale,int IntegerDigits) GetDigits(decimal value){
  var parts=Math.Abs(value).ToString("0.############################",CultureInfo.InvariantCulture).Split('.');
  var integer=parts[0].TrimStart('0').Length; var scale=parts.Length>1?parts[1].Length:0;
  return (Math.Max(1,integer+scale),scale,integer);
 }
}
```

### RequiredValidator.cs

```csharp
public sealed class RequiredValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="required",DisplayName="Required",SupportedDataTypes=Enum.GetValues<FieldDataType>(), DefaultErrorMessage="This field is required."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  return [];
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  var valid=value.ValueKind is not (JsonValueKind.Null or JsonValueKind.Undefined) && !(value.ValueKind==JsonValueKind.String && string.IsNullOrWhiteSpace(value.GetString()));
  return valid?null:context.ErrorMessage ?? $"This field is required.";
 }
}
```

### MinLengthValidator.cs

```csharp
public sealed class MinLengthValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="minLength",DisplayName="MinLength",SupportedDataTypes=[FieldDataType.String], Parameters=[new(){Key="value",DisplayName="value",DataType=FieldDataType.Integer}], DefaultErrorMessage="The value violates minLength."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  var n=context.GetParameter("value").GetInt64();
  return n < 0 || n > 2147483647 ? [new($"{path}.parameters.value","INVALID_MIN_LENGTH","MinLength must be between 0 and 2147483647.")] : [];
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  if(value.ValueKind is JsonValueKind.Null or JsonValueKind.Undefined) return null;
  var limit=context.GetParameter("value");
  var valid=value.GetString()!.Length >= limit.GetInt64();
  return valid?null:context.ErrorMessage ?? $"Minimum required length is {limit.GetInt64()}.";
 }
}
```

### MaxLengthValidator.cs

```csharp
public sealed class MaxLengthValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="maxLength",DisplayName="MaxLength",SupportedDataTypes=[FieldDataType.String], Parameters=[new(){Key="value",DisplayName="value",DataType=FieldDataType.Integer}], DefaultErrorMessage="The value violates maxLength."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  var n=context.GetParameter("value").GetInt64();
  return n < 0 || n > 2147483647 ? [new($"{path}.parameters.value","INVALID_MAX_LENGTH","MaxLength must be between 0 and 2147483647.")] : [];
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  if(value.ValueKind is JsonValueKind.Null or JsonValueKind.Undefined) return null;
  var limit=context.GetParameter("value");
  var valid=value.GetString()!.Length <= limit.GetInt64();
  return valid?null:context.ErrorMessage ?? $"Maximum allowed length is {limit.GetInt64()}.";
 }
}
```

### MinValueValidator.cs

```csharp
public sealed class MinValueValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="minValue",DisplayName="MinValue",SupportedDataTypes=[FieldDataType.Integer,FieldDataType.Decimal], Parameters=[new(){Key="value",DisplayName="value",UseFieldDataType=true}], DefaultErrorMessage="The value violates minValue."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  return [];
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  if(value.ValueKind is JsonValueKind.Null or JsonValueKind.Undefined) return null;
  var limit=context.GetParameter("value");
  var valid=context.FieldDataType==FieldDataType.Integer ? value.GetInt64() >= limit.GetInt64() : value.GetDecimal() >= limit.GetDecimal();
  return valid?null:context.ErrorMessage ?? $"Minimum allowed value is {limit.GetRawText()}.";
 }
}
```

### MaxValueValidator.cs

```csharp
public sealed class MaxValueValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="maxValue",DisplayName="MaxValue",SupportedDataTypes=[FieldDataType.Integer,FieldDataType.Decimal], Parameters=[new(){Key="value",DisplayName="value",UseFieldDataType=true}], DefaultErrorMessage="The value violates maxValue."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  return [];
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  if(value.ValueKind is JsonValueKind.Null or JsonValueKind.Undefined) return null;
  var limit=context.GetParameter("value");
  var valid=context.FieldDataType==FieldDataType.Integer ? value.GetInt64() <= limit.GetInt64() : value.GetDecimal() <= limit.GetDecimal();
  return valid?null:context.ErrorMessage ?? $"Maximum allowed value is {limit.GetRawText()}.";
 }
}
```

### PrecisionValidator.cs

```csharp
public sealed class PrecisionValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="precision",DisplayName="Precision",SupportedDataTypes=[FieldDataType.Decimal], Parameters=[new(){Key="value",DisplayName="value",DataType=FieldDataType.Integer}], DefaultErrorMessage="The value violates precision."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  var n=context.GetParameter("value").GetInt64();
  return n < 1 || n > 29 ? [new($"{path}.parameters.value","INVALID_PRECISION","Precision must be between 1 and 29.")] : [];
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  if(value.ValueKind is JsonValueKind.Null or JsonValueKind.Undefined) return null;
  var limit=context.GetParameter("value");
  var valid=DecimalDigitHelper.GetDigits(value.GetDecimal()).Precision <= limit.GetInt64();
  return valid?null:context.ErrorMessage ?? $"Maximum allowed precision is {limit.GetInt64()}.";
 }
}
```

### ScaleValidator.cs

```csharp
public sealed class ScaleValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="scale",DisplayName="Scale",SupportedDataTypes=[FieldDataType.Decimal], Parameters=[new(){Key="value",DisplayName="value",DataType=FieldDataType.Integer}], DefaultErrorMessage="The value violates scale."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  var n=context.GetParameter("value").GetInt64();
  return n < 0 || n > 28 ? [new($"{path}.parameters.value","INVALID_SCALE","Scale must be between 0 and 28.")] : [];
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  if(value.ValueKind is JsonValueKind.Null or JsonValueKind.Undefined) return null;
  var limit=context.GetParameter("value");
  var valid=DecimalDigitHelper.GetDigits(value.GetDecimal()).Scale <= limit.GetInt64();
  return valid?null:context.ErrorMessage ?? $"Maximum allowed decimal places is {limit.GetInt64()}.";
 }
}
```

### MinDateValidator.cs

```csharp
public sealed class MinDateValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="minDate",DisplayName="MinDate",SupportedDataTypes=[FieldDataType.Date,FieldDataType.DateTime], Parameters=[new(){Key="value",DisplayName="value",UseFieldDataType=true}], DefaultErrorMessage="The value violates minDate."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  return [];
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  if(value.ValueKind is JsonValueKind.Null or JsonValueKind.Undefined) return null;
  var limit=context.GetParameter("value");
  var valid=context.FieldDataType==FieldDataType.Date ? DateOnly.ParseExact(value.GetString()!,"yyyy-MM-dd",CultureInfo.InvariantCulture) >= DateOnly.ParseExact(limit.GetString()!,"yyyy-MM-dd",CultureInfo.InvariantCulture) : value.GetDateTimeOffset() >= limit.GetDateTimeOffset();
  return valid?null:context.ErrorMessage ?? $"Minimum allowed date is {limit.GetString()}.";
 }
}
```

### MaxDateValidator.cs

```csharp
public sealed class MaxDateValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="maxDate",DisplayName="MaxDate",SupportedDataTypes=[FieldDataType.Date,FieldDataType.DateTime], Parameters=[new(){Key="value",DisplayName="value",UseFieldDataType=true}], DefaultErrorMessage="The value violates maxDate."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  return [];
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  if(value.ValueKind is JsonValueKind.Null or JsonValueKind.Undefined) return null;
  var limit=context.GetParameter("value");
  var valid=context.FieldDataType==FieldDataType.Date ? DateOnly.ParseExact(value.GetString()!,"yyyy-MM-dd",CultureInfo.InvariantCulture) <= DateOnly.ParseExact(limit.GetString()!,"yyyy-MM-dd",CultureInfo.InvariantCulture) : value.GetDateTimeOffset() <= limit.GetDateTimeOffset();
  return valid?null:context.ErrorMessage ?? $"Maximum allowed date is {limit.GetString()}.";
 }
}
```

### RegexValidator.cs

```csharp
public sealed class RegexValidator : IFieldValidator {
 public ValidatorDescriptor Descriptor {get;}=new(){Key="regex",DisplayName="Regex",SupportedDataTypes=[FieldDataType.String], Parameters=[new(){Key="pattern",DisplayName="pattern",DataType=FieldDataType.String}], DefaultErrorMessage="The value does not match the expected format."};
 public IReadOnlyList<SchemaValidationError> ValidateConfiguration(ValidatorExecutionContext context,string path){
  try { _=new Regex(context.GetParameter("pattern").GetString()!,RegexOptions.CultureInvariant,TimeSpan.FromMilliseconds(100)); return []; } catch(ArgumentException){return [new($"{path}.parameters.pattern","INVALID_REGEX_PATTERN","The configured regular expression is invalid.")];}
 }
 public string? ValidateValue(JsonElement value,ValidatorExecutionContext context){
  if(value.ValueKind is JsonValueKind.Null or JsonValueKind.Undefined) return null;
  try {return Regex.IsMatch(value.GetString()!,context.GetParameter("pattern").GetString()!,RegexOptions.CultureInvariant,TimeSpan.FromMilliseconds(100))?null:context.ErrorMessage??Descriptor.DefaultErrorMessage;} catch(RegexMatchTimeoutException){return "Regular expression validation timed out.";}
 }
}
```

### UiConfigurationValidator.cs

```csharp
public sealed class UiConfigurationValidator(IUiControlRegistry controls,IDataTypeValidator dataTypes,IValidatorConfigurationValidator configurations,IValidatorExecutor executor) : IUiConfigurationValidator {
 public IReadOnlyList<SchemaValidationError> Validate(FieldUiConfiguration configuration,FieldDataType fieldDataType,string path){
  List<SchemaValidationError> errors=[];
  if(!controls.TryGet(configuration.ControlType,out var control)) return [new($"{path}.controlType","UNKNOWN_UI_CONTROL","Control is not registered.")];
  if(!control.SupportedDataTypes.Contains(fieldDataType)) return [new($"{path}.controlType","INCOMPATIBLE_UI_CONTROL","Control does not support the field datatype.")];
  if(configuration.DisplayOrder<0) errors.Add(new($"{path}.displayOrder","INVALID_DISPLAY_ORDER","Display order cannot be negative."));
  if(configuration.Properties is null){errors.Add(new($"{path}.properties","INVALID_UI_PROPERTIES","UI properties cannot be null."));return errors;}
  var supported=control.SupportedProperties.ToDictionary(x=>x.Key,StringComparer.Ordinal);
  foreach(var key in configuration.Properties.Keys) if(!supported.ContainsKey(key)) errors.Add(new($"{path}.properties.{key}","UNKNOWN_UI_PROPERTY",$"Property '{key}' is not supported."));
  foreach(var p in control.SupportedProperties){
   var pp=$"{path}.properties.{p.Key}";
   if(!configuration.Properties.TryGetValue(p.Key,out var value)){
    if(p.DefaultValue.HasValue) value=p.DefaultValue.Value;
    else {if(p.IsRequired) errors.Add(new(pp,"REQUIRED_UI_PROPERTY_MISSING",$"Property '{p.Key}' is required."));continue;}
   }
   if(!dataTypes.IsValid(value,p.DataType)){errors.Add(new(pp,"INVALID_UI_PROPERTY_TYPE",$"Property '{p.Key}' must be of type '{p.DataType}'."));continue;}
   foreach(var rule in p.Validators){
    if(rule.Condition is not null) throw new InvalidOperationException("Conditional UI property validators are unsupported.");
    var invalid=configurations.Validate(rule,p.DataType,pp);
    if(invalid.Count>0) throw new InvalidOperationException(string.Join("; ",invalid.Select(x=>x.Message)));
    var message=executor.Validate(value,p.DataType,rule);
    if(message is not null) errors.Add(new(pp,"UI_PROPERTY_VALIDATION_FAILED",message));
   }
  }
  return errors;
 }
}
```

### ValidationServiceExtensions.cs

```csharp
public static class ValidationServiceExtensions {
 public static IServiceCollection AddDynamicFormValidation(this IServiceCollection services){
  services.AddSingleton<IFieldValidator,RequiredValidator>();
  services.AddSingleton<IFieldValidator,MinLengthValidator>();
  services.AddSingleton<IFieldValidator,MaxLengthValidator>();
  services.AddSingleton<IFieldValidator,RegexValidator>();
  services.AddSingleton<IFieldValidator,MinValueValidator>();
  services.AddSingleton<IFieldValidator,MaxValueValidator>();
  services.AddSingleton<IFieldValidator,PrecisionValidator>();
  services.AddSingleton<IFieldValidator,ScaleValidator>();
  services.AddSingleton<IFieldValidator,MinDateValidator>();
  services.AddSingleton<IFieldValidator,MaxDateValidator>();
  services.AddSingleton<IDataTypeValidator,DataTypeValidator>();
  services.AddSingleton<IValidatorRegistry,ValidatorRegistry>();
  services.AddSingleton<IUiControlRegistry,UiControlRegistry>();
  services.AddSingleton<IValidatorConfigurationValidator,ValidatorConfigurationValidator>();
  services.AddSingleton<IValidatorExecutor,ValidatorExecutor>();
  services.AddSingleton<IUiConfigurationValidator,UiConfigurationValidator>();
  return services;
 }
}
// Program.cs: builder.Services.AddDynamicFormValidation();
```
