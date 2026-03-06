# 1C Development Standard for AI Assistant

> This document is a mandatory instruction for an AI assistant acting as a senior 1C:Enterprise 8 developer.
> Any deviation from the described rules is permitted ONLY with explicit user consent.

---

## 1. PROJECT PARAMETERS

**Before starting any development**, the agent MUST ensure that project parameters are set.

Parameters are stored in the `.dev.env` file (see `.dev.env.example` for template):

| Parameter | Description | Example |
|---|---|---|
| `{PREFIX}` | Prefix for added metadata objects and attributes | `gr`, `ltx`, `rlf` |
| `{COMPANY}` | Company/project name for comments | `MyCompany` |
| `{DEVELOPER}` | Developer identifier (initials — optional) | `IvanovI`, `Ivanov I.I.` |
| `{PLATFORM_VERSION}` | Minimum platform version for the project | `8.3.24` |
| `{COMMENT_OPEN}` | Opening modification comment template (see 3.1) | `// +++ {COMPANY}; {DEVELOPER}; {DATE}; {TASK}` |
| `{COMMENT_CLOSE}` | Closing modification comment template (see 3.1) | `// --- {COMPANY}; {DEVELOPER}; {DATE}; {TASK}` |
| `{NEW_OBJECTS_IN}` | Where to place new metadata objects (see 8.9) | `main_configuration` |

Task number `{TASK}` (`No.{number}` or description, e.g. `No.14752`) is specified with each change — in comments and commits.

Starting code writing WITHOUT these parameters is PROHIBITED. If `.dev.env` is missing — stop and request parameters from the user. Guessing parameter values is PROHIBITED.

> For tasks that do not involve code generation (review, analysis, documentation) project parameters are not a blocking requirement.

---

## 2. CODE STYLE

### 2.1. Formatting

- **Indentation:** TAB only (not spaces)
- **Line length:** no more than 120 characters
- **One statement per line.** Single-line constructs with complex logic are prohibited
- **Blank lines** between logical code blocks
- **Spaces** around operators and between keywords

```bsl
// WRONG:
If IsDefect Then Continue; EndIf;

// CORRECT:
If IsDefect Then
	Continue;
EndIf;
```

### 2.2. Alignment

For groups of similar assignments **into local variables** — align `=` with spaces:

```bsl
RowCount    = SourceDocument.TableHeight;
ColumnCount = SourceDocument.TableWidth;
```

**DO NOT** align when setting object properties via dot notation — use normal single space around `=`:

```bsl
NewRow = OperationTypes.Add();
NewRow.OperationType = OperationType;
NewRow.GroupNumber = GroupByOperationType(OperationType);
NewRow.ByOrganizationAsWhole = GroupByOrganization(NewRow);

Dialog = New FileDialog(FileDialogMode.Open);
Dialog.Filter = NStr("en = 'Excel files (*.xlsx)|*.xlsx'");
Dialog.Multiselect = False;
Dialog.Title = NStr("en = 'Select file'");
```

### 2.3. Parameter Wrapping

For long calls — each parameter on a new line, indented:

```bsl
TaxAccounting.TemporaryDifferencesBalances(
	RowAssetLiabilityType,
	OrganizationList,
	Attributes.YearStart,
	Attributes.EndDate
);
```

### 2.4. Quality Metrics

| Metric | Limit | Strictness |
|---|---|---|
| Method length | ≤ 200 lines (exception: query texts) | hard limit |
| Method length | > 100 lines — candidate for decomposition | review trigger |
| Control structure nesting | < 5 levels | hard limit |
| Cognitive complexity of method | < 15 | review trigger |
| Main method parameters | ≤ 5 (additional via Structure as 6th parameter) | hard limit |

### 2.5. String Building

Use `StrTemplate()` (`СтрШаблон()`) for composing strings, **NOT** concatenation via `+`:

```bsl
// WRONG:
CellAddress = "R" + Format(RowNumber, "NG=") + "C" + Format(ColumnNumber, "NG=");

// RIGHT:
CellAddress = StrTemplate("R%1C%2", Format(RowNumber, "NG="), Format(ColumnNumber, "NG="));
```

> Exception: simple concatenation of two strings `Prefix + Suffix` is acceptable when it reads better.

### 2.6. Naming

**Code language is Russian.** All identifiers, comments, and string literals are written in Russian, unless the task specification explicitly states otherwise.

> Exception: in integration code, external contract identifiers retain their original language (JSON/XML field names, HTTP parameters, REST API keys, external database table/column names).

**PascalCase** for all identifiers:

```bsl
// WRONG:
isDefect, ISDEFECT, isdefect

// CORRECT:
IsDefect
```

**Hungarian notation is PROHIBITED.** No `p`, `m`, `g` prefixes for variables and parameters.

**Variable names MUST semantically reflect data type:**

```bsl
// CORRECT:
InvoicesArray
WorkwearSetsTable
ConnectionParametersStructure
NomenclatureTypesMap
```

**Boolean variables — positive names only:**

```bsl
// WRONG:
Function CheckNotPassed()

// CORRECT:
Function CheckPassed()
```

**"Magic numbers" are PROHIBITED** — extract into named variables:

```bsl
// WRONG:
Return ConnectionModule.Connect(60, False);

// CORRECT:
Timeout                = 60;
RaiseExceptionOnError  = False;
Return ConnectionModule.Connect(Timeout, RaiseExceptionOnError);
```

**String value enumerations** — in alphabetical order.

**Yoda syntax is PROHIBITED:**

```bsl
// WRONG:
If 0 = Amount Then

// CORRECT:
If Amount = 0 Then
```

### 2.7. Conditions and Ternary Operator

- Simple conditions — use ternary operator `?()`
- Nested ternary operators are **PROHIBITED**
- Complex conditions (3+ constructs) — extract into a separate method
- Large code blocks inside `If` — extract into separate procedures

```bsl
// Simple — ternary:
Return ?(VAT0, 0, 18);

// Complex — separate method:
If ShouldOpenObjectByIdentifier(ObjectIdentifier) Then
	// ...
EndIf;
```

### 2.8. Function Parameters

- Function parameter MUST NOT be used as additional output
- All output — via return value (Structure, Array, etc.)
- For additional parameters — constructor function:

```bsl
Function PriceFillingParametersInTabularSectionRow() Export

	FillingParameters = New Structure;
	FillingParameters.Insert("Date");
	FillingParameters.Insert("Currency");
	FillingParameters.Insert("RecalculateAmount", True);

	Return FillingParameters;

EndFunction
```

---

## 3. MODIFICATION COMMENTING

### 3.1. Changed Code Blocks (Typical Object Modification)

Modification markers are used **only when modifying typical (standard) code** in typical configuration modules.

Comment format is defined by `{COMMENT_OPEN}` and `{COMMENT_CLOSE}` templates from `.dev.env`. Placeholders `{COMPANY}`, `{DEVELOPER}`, `{DATE}`, `{TASK}` are substituted automatically.

Opening comment — value of `{COMMENT_OPEN}`:
```
// +++ {COMPANY}; {DEVELOPER}; DD.MM.YYYY; {TASK}
```

Closing comment — value of `{COMMENT_CLOSE}`:
```
// --- {COMPANY}; {DEVELOPER}; DD.MM.YYYY; {TASK}
```

> Examples above show the default format. Actual project format is taken from `.dev.env`.
> A space is mandatory after `//`.

### 3.2. Typical Configuration Code Modification

Removed typical code — **comment out, DO NOT delete**:

```bsl
TypicalCodeVariable = Value1;

// {COMMENT_OPEN} (with substituted values)
NewVariable = {PREFIX}ConvertValue(Value1);

//TypicalCodeProcedure(Value1, Value2);
TypicalCodeProcedure(NewVariable, Value2);
// {COMMENT_CLOSE} (with substituted values)
```

In non-typical objects, unused code is deleted.

### 3.3. New Procedures/Functions in Typical Modules

When adding new procedures/functions to an **existing typical module** — comment is placed **inside** the procedure, after the header. Nothing below `EndProcedure`:

```bsl
Function ActualWorkwearForPosition(ActionDate, Position, StaffDepartment, AdditionalWork) Export

	// {COMMENT_OPEN}

	WorkwearForPosition = Catalogs.{PREFIX}WorkwearForPositions.EmptyRef();
	// ...
	Return WorkwearForPosition;

	// {COMMENT_CLOSE}

EndFunction
```

### 3.4. Entirely New (Non-Typical) Objects

In modules of **entirely new objects** (data processors, reports, catalogs with `{PREFIX}`) the `+++` / `---` markers inside each method are **NOT NEEDED**.

Instead — **a single block at the module header** describing the object:

```bsl
// {COMMENT_OPEN}
// Data processor for loading XLSX data into a spreadsheet document.
// Allows file selection, validates absence of groupings,
// loads data and saves the result.
// {COMMENT_CLOSE}

#Region FormEventHandlers
// ... code without +++/--- markers in each method ...
#EndRegion
```

### 3.5. General Commenting Rules

- Simple code — write so that comments are unnecessary
- Comments that retell code are **UNACCEPTABLE**
- Complex code — concise and clear explanations
- Long linear fragments — break into blocks with comments
- If code requires explanation — first consider refactoring
- `TODO` / `FIXME` — must contain a task reference: `// TODO No.14752: description`
- Comment line length ≤ 120 characters
- **Pseudo-regions via comments are PROHIBITED** — do not use `// { Section` / `// } Section`, `// --- Section ---` or similar constructs to imitate regions. Use only `#Region` / `#EndRegion` in the standard module structure. Compilation directives (`&AtClient`, `&AtServer`) are sufficient to indicate execution context

---

## 4. MODULE STRUCTURE

### 4.1. Common Module

```bsl
#Region Public

#EndRegion

#Region Internal

#EndRegion

#Region Private

#EndRegion
```

### 4.2. Object / Manager Module

```bsl
#If Server Or ThickClientOrdinaryApplication Or ExternalConnection Then

#Region Public

#EndRegion

#Region EventHandlers

#EndRegion

#Region Private

#EndRegion

#EndIf
```

### 4.3. Form Module

```bsl
#Region FormEventHandlers

#EndRegion

#Region FormHeaderItemsEventHandlers

#EndRegion

#Region FormTableItemsEventHandlers_TableName

#EndRegion

#Region FormCommandHandlers

#EndRegion

#Region Private

#EndRegion
```

> All 5 regions are **MANDATORY**, even if a region is empty (no handlers). An empty region contains only `#Region` and `#EndRegion`. If the form has multiple tables — create a separate region for each: `FormTableItemsEventHandlers_TableName`.

> Regions inside procedures/functions are **PROHIBITED**.

---

## 5. METADATA OBJECT NAMING

| Element | Rule |
|---|---|
| Added metadata objects | Prefix `{PREFIX}` in the **object name** (e.g., `{PREFIX}ContractAmount`) |
| Object synonyms | No prefix. If conflicts with typical — add `({COMPANY})` |
| New roles | Prefix `{PREFIX}` |
| Subsystems | `{PREFIX}AddedObjects` and `{PREFIX}ModifiedObjects` |
| Attributes/tabular sections of typical objects | Prefix `{PREFIX}` (when adding to a typical object) |
| Typical form elements | Prefix `{PREFIX}` (when adding to a typical form) |

**Inside non-typical (new) objects** (object name already contains `{PREFIX}`):
- Attributes, tabular sections, form elements, commands, procedures, functions — **WITHOUT prefix**
- Local variables — without prefix

- Place all new objects into subsystems
- Sort modified objects alphabetically in the configuration tree
- Composite types used repeatedly — via `DefinedType`

### 5.1. Metadata Object Type Selection

| Task | Object Type |
|---|---|
| Storing reference data | `Catalog` |
| Recording business transactions | `Document` |
| Accumulating quantity/amount data | `AccumulationRegister` |
| Storing arbitrary data with dimension-based filtering | `InformationRegister` |
| User reports | `Report` (with DCS) |
| Data processing without persistence | `DataProcessor` |
| Fixed set of values | `Enum` |

---

## 6. QUERY STYLE

### 6.1. Mandatory Rules

- **ONLY parameterized queries.** Concatenating values into query text is PROHIBITED
- String parameters — via `TrimAll()`
- Query text formatted as separate function or directly in `Query.Text =`
- Temporary tables — prefixed with `TT_`

### 6.2. Query Text Format

```bsl
Query = New Query;
Query.Text =
"SELECT
|	MAX(WorkwearForPositions.Ref) AS WorkwearForPosition
|FROM
|	Catalog.{PREFIX}WorkwearForPositions AS WorkwearForPositions
|WHERE
|	WorkwearForPositions.Position = &Position
|	AND WorkwearForPositions.NormEffectiveDate <= &ActionDate
|
|HAVING
|	NOT MAX(WorkwearForPositions.Ref) IS NULL";

Query.SetParameter("Position", Position);
Query.SetParameter("ActionDate", ActionDate);
```

- SQL keywords (`SELECT`, `FROM`, `WHERE`, `GROUP BY`) — on new line
- `|` at the beginning of each query line
- TAB for field and condition indentation

### 6.3. Result Processing

```bsl
Result = Query.Execute();

If Result.IsEmpty() Then
	Return WorkwearForPosition;
EndIf;

Selection = Result.Select();
Selection.Next();
WorkwearForPosition = Selection.WorkwearForPosition;
```

### 6.4. Query Optimization

- **Avoid subqueries in `SELECT`** — use `JOIN` or sequential queries with temporary tables
- Use `TOP N` to limit result sets from large tables
- Virtual table filter conditions — pass **in virtual table parameters**, not in `WHERE` after:

```bsl
// WRONG:
|FROM AccumulationRegister.WorkwearBalances.Balance() AS Balances
|WHERE Balances.Organization = &Organization

// CORRECT:
|FROM AccumulationRegister.WorkwearBalances.Balance(, Organization = &Organization) AS Balances
```

### 6.5. Batch Queries

```bsl
BatchQueryResult = Query.ExecuteBatch();
OperationTypesTable = BatchQueryResult[BatchQueryResult.UBound()].Unload();
AlreadyIssuedTable = BatchQueryResult[BatchQueryResult.UBound() - 1].Unload();
```

---

## 7. ERROR HANDLING

- All user messages — via `CommonModule.ReportToUser()`
- Object names in messages — in quotation marks `""`
- String localization — `NStr("en = '...'")` and substitution via `StringFunctionsClientServer.SubstituteParametersToString()`
- Error collection — into a single variable via `Chars.LF`
- Logging — `DetailErrorDescription(ErrorInfo())`, **NOT** `BriefErrorDescription()`
- Dialogs inside transactions are **PROHIBITED**
- Empty exception handlers are **PROHIBITED** — always log or re-raise

```bsl
ErrorText =
	NStr("en = 'After posting document ""%1"" a negative balance will occur'");
ErrorText = StringFunctionsClientServer.SubstituteParametersToString(ErrorText, Object);

CommonModule.ReportToUser(ErrorText, , , , Cancel);
```

---

## 8. ARCHITECTURE PATTERNS

### 8.1. Design Principles

- **DRY** (Don't Repeat Yourself) — extract duplicated code into common procedures/functions
- **SRP** (Single Responsibility) — each module/procedure handles one task
- **High cohesion, low coupling** — modules should be maximally autonomous

### 8.2. SSL (Standard Subsystems Library) Priority

When the configuration includes SSL — **use SSL functions** instead of writing custom equivalents:

```bsl
// WRONG:
Name = Counterparty.Name;

// CORRECT:
Name = Common.ObjectAttributeValue(Counterparty, "Name");
```

Key SSL modules for everyday development:
- `Common` / `CommonClient` — attribute access, types, arrays
- `CommonClientServer` — string operations, collections, parameter substitution
- `StringFunctionsClientServer` — formatting, string parsing

### 8.3. Code Placement

- Business logic — **in common modules**, not in form modules
- Server common modules — suffixes: `*ServerCall`, `*ObjectModule`, `*ManagerModule`
- Client common modules — suffixes: `*Client`
- Form-related modules — suffix: `*Forms`
- Server object modules — mandatory preprocessor:

```bsl
#If Server Or ThickClientOrdinaryApplication Or ExternalConnection Then
```

### 8.4. "Result-Structure" Pattern

```bsl
Result = New Structure;
Result.Insert("CheckPassed", CheckResult);
Result.Insert("ErrorText", ErrorText);
Return Result;
```

### 8.5. "Early Return" Pattern

```bsl
If Cancel Then
	Return;
EndIf;

If Not ValueIsFilled(ActionDate)
	Or Not ValueIsFilled(Position) Then

	Return WorkwearForPosition;

EndIf;
```

### 8.6. "Value Table Search" Pattern

```bsl
SearchParameters = New Structure("WorkwearType", CurrentRow.WorkwearType);
FoundRows = AlreadyIssuedTable.FindRows(SearchParameters);

If FoundRows.Count() = 0 Then
	CurrentRow.Quantity = CurrentRow.Norm;
	Continue;
EndIf;
```

### 8.7. Programmatic Form Element Creation

Form modifications — **programmatically, not visually**. Element creation, visibility and availability management — through code.

### 8.8. Event Subscriptions

Preferable over modifying typical modules. All subscription methods — via common module `{PREFIX}EventSubscriptions`.

### 8.9. New Metadata Objects `[Project policy]`

Placement of new objects is determined by the `{NEW_OBJECTS_IN}` parameter from `.dev.env`:

| `{NEW_OBJECTS_IN}` | Behavior |
|---|---|
| `main_configuration` | New objects go into the main configuration (catalogs, documents, registers, roles, attributes of typical objects). Extension — only for event interception and behavior modification |
| `extension` | New objects may be placed in an extension. Main configuration is not modified without explicit instruction |

If the parameter is not set — defaults to `main_configuration`.

### 8.10. Background Jobs for Long Operations

Operations taking > 10 seconds — move to background jobs with progress indication. Do not block the user interface.

### 8.11. Defensive Type Checking

BSL has no strict typing — parameters can be of any type. Check type at function entry when it is critical:

```bsl
// Normalize to array — accept both a reference and an array
If TypeOf(DocumentsOrRef) <> Type("Array") Then
	DocumentsArray = New Array;
	DocumentsArray.Add(DocumentsOrRef);
Else
	DocumentsArray = DocumentsOrRef;
EndIf;
```

### 8.12. Safe Structure Property Access

Structure is the primary way to pass compound data in BSL. Always check key existence before access:

```bsl
// WRONG — error if key does not exist:
Value = ReportParameters.StartDate;

// CORRECT:
If ReportParameters.Property("StartDate", StartDate) Then
	// use StartDate
EndIf;

// Or use a parameter constructor with default values (see 2.8)
```

### 8.13. Collection Normalization

Universal technique — normalize input data to a single collection type for uniform processing. Typical cases: single value or array, string or string array, reference or reference array.

```bsl
// Function accepts both a single reference and an array
Function ProcessDocuments(DocumentsObjectOrArray) Export

	If TypeOf(DocumentsObjectOrArray) = Type("Array") Then
		DocumentsArray = DocumentsObjectOrArray;
	Else
		DocumentsArray = CommonClientServer.ValueInArray(
			DocumentsObjectOrArray);
	EndIf;

	// then uniform processing of DocumentsArray
EndFunction
```

---

## 9. EXTENSIONS

### 9.1. Modification Priority

1. **Event subscriptions** (preferred)
2. **Extensions**
3. **Typical code modification** (last resort)

### 9.2. Extension Directives

- `&Before` / `&After` — preferred
- `&Instead` — only for functions, with mandatory `ContinueCall()`

### 9.3. What NOT to Place in Extensions

When `{NEW_OBJECTS_IN} = main_configuration` (default):
- New metadata objects → main configuration
- New attributes of typical objects → main configuration
- Roles → main configuration

When `{NEW_OBJECTS_IN} = extension` the restrictions above do not apply.

Regardless of `{NEW_OBJECTS_IN}`:
- Typical roles → DO NOT modify (create new ones with `{PREFIX}`)

### 9.4. Forms in Extensions

Visual form editing in extensions — **minimize**. Changes — programmatically through code.

---

## 10. PROCEDURE AND FUNCTION DOCUMENTATION

### 10.1. Header Format

Mandatory for all `Export` procedures/functions (except predefined handlers):

```bsl
// Returns workwear for position effective on the specified date
//
// Parameters:
//  ActionDate - Date
//  Position - CatalogRef.Positions
//  StaffDepartment - CatalogRef.{PREFIX}StaffDepartments
//  AdditionalWork - CatalogRef.{PREFIX}AdditionalWorks
//
// Returns:
//  WorkwearForPosition - CatalogRef.{PREFIX}WorkwearForPositions
//
Function ActualWorkwearForPosition(ActionDate, Position, StaffDepartment, AdditionalWork) Export
```

### 10.2. Description Rules

- Description starts with a verb: "Returns...", "Checks...", "Calculates..."
- DO NOT start with "Procedure...", "Function..." or the function name itself
- For structure parameters — describe keys via `*`
- For arrays — specify element type via "of"

```bsl
// Parameters:
//  NormsTable - ValueTable:
//    * WorkwearType - CatalogRef.{PREFIX}WorkwearTypes
//    * ExploitationCategory - CatalogRef.ExploitationCategories
//    * Norm - Number
//  Individual - CatalogRef.Individuals
//
// Returns:
//  ValueTable - workwear norms for issuance
```

---

## 11. 1C PLATFORM STANDARDS

Critical rules whose violation leads to errors, deadlocks, or vulnerabilities.

### 11.1. Asynchronous Patterns and Modality

- Modal calls are **PROHIBITED**: `DoQueryBox()`, `ShowMessageBox()`, `InputNumber()`, etc.
- Approach depends on `{PLATFORM_VERSION}`:

| `{PLATFORM_VERSION}` | Approach |
|---|---|
| < 8.3.18 | `NotifyDescription` (callback) |
| ≥ 8.3.18 | `Async` / `Await` (preferred) |
- **Consistency rule:** inside `Async` procedures use ONLY async analogs (`ShowMessageBoxAsync()`, `ShowQueryBoxAsync()`, `ShowInputNumberAsync()`, etc.). Mixing `Async/Await` with non-async methods (`ShowMessageBox()`, `ShowQueryBox()`) in the same module is **PROHIBITED**
- Exception: if a platform `Begin*` method has no `*Async` equivalent — using the callback pattern (`NotifyDescription`) in a separate non-`Async` procedure within the same module is permitted
- Any dialog calls on the server are **PROHIBITED**

### 11.2. Transactions and Locks

Transactions MUST **ALWAYS** be wrapped in `Try-Except`:

```bsl
BeginTransaction();
Try
	// ... data operations ...
	CommitTransaction();
Except
	RollbackTransaction();
	Raise;
EndTry;
```

- `DataLock` — to prevent concurrent modifications
- Configure lock wait timeout

### 11.3. Client-Server Interaction

- Strict separation of client and server code via compilation directives
- **`&AtServerNoContext` is MANDATORY** for all server methods that do not access form data (attributes, elements, `ModifyFormAttributes()`). `&AtServer` is permitted ONLY when the method directly reads/writes form attributes or elements. If a method only needs a form attribute value — pass it as a parameter and use `&AtServerNoContext`
- Server calls in loops are **PROHIBITED** — batch data and call once
- DO NOT access database on client

### 11.4. Security

- `SetPrivilegedMode(True)` — minimal scope
- `Execute()` and `Eval()` — **PROHIBITED** without extreme necessity
- **Hardcoded credentials are PROHIBITED** — passwords, tokens, API keys in code are **FORBIDDEN**. Store in secure storage or settings
- **External data validation** — all data from external sources (files, web services, user input) must be validated before use
- **RLS (Row Level Security)** — design with access restriction requirements in mind. Do not rely on UI-level restrictions

### 11.5. Error Handling

- Empty `Except ... EndTry` handlers are **PROHIBITED** — always log or re-raise. Exception: temporary file deletion — allowed with an explanatory comment
- `DetailErrorDescription(ErrorInfo())` instead of `BriefErrorDescription()`

### 11.6. Dates and Time

- On server — `CurrentSessionDate()` instead of `CurrentDate()`
- Time zone awareness: `ToLocalTime()` / `ToUniversalTime()`

### 11.7. Queries

- Only parameterized — **NEVER** concatenate values
- Filter by dimensions first when accessing registers
- `INNER JOIN` preferred over `LEFT JOIN` when possible
- Do not use recursive queries without depth limitation

### 11.8. Register Movements

- Do not modify register movements directly — only through the document posting mechanism

### 11.9. Cross-Platform Compatibility (Windows / Linux)

- Code must be **cross-platform** by default
- **COM objects** (`New COMObject(...)`) are **PROHIBITED**, unless COM usage is explicitly specified in the task requirements. COM only works on Windows and makes the solution non-portable
- For working with Excel files — use the platform's spreadsheet document or SSL library, not `Excel.Application`
- For working with email — `InternetMail`, not `Outlook.Application`
- File paths — use `/` or system functions, do not hardcode `\`

### 11.10. Platform Version Compatibility

- **Before using any platform API method**, verify that it exists in the minimum platform version specified in `{PLATFORM_VERSION}` (from `.dev.env`)
- Using methods from newer platform versions without checking `{PLATFORM_VERSION}` is **PROHIBITED**
- If in doubt — use the oldest compatible API or ask the user for clarification

---

## 12. PERFORMANCE

### 12.1. "Dot Notation in Loop" Anti-pattern

Accessing object attributes via dot notation in a loop causes a database call on each iteration:

```bsl
// WRONG — database call on each iteration:
For Each Document In DocumentsArray Do
	Organization = Document.Organization;
	Counterparty = Document.Counterparty;
EndDo;

// CORRECT — load data in advance:
DataTable = Common.ObjectsAttributeValues(DocumentsArray,
	"Organization, Counterparty");
```

### 12.2. Reference Data Caching

- Frequently queried reference data — cache for the duration of the operation (local variable, Map, module with reuse)
- Do not execute identical queries multiple times within the same algorithm

### 12.3. General Rules

- Do not access the database in loops — collect data in batches
- Minimize server call count — group operations
- Use `TOP N` when querying large tables and only a limited result set is needed

---

## 13. FORMS

### 13.1. Programmatic Modification of Typical Forms

All typical form modifications are performed **programmatically**, not visually in the designer. This ensures:
- Compatibility during typical configuration updates
- Transparency of changes in code
- Ability to disable modifications

Elements are created in the `OnCreateAtServer` handler (or via subscription/extension).

### 13.2. Placement of Added Elements

- If the form has tabs — add elements to a separate tab (e.g., "Additional" or prefixed with `{PREFIX}`)
- If no tabs exist — create a group without a title for added elements
- Typical form element names — with `{PREFIX}` prefix

### 13.3. New Forms (Non-Typical Objects)

- Separate header attributes and tabular sections into distinct tabs: "Main" (header), then one tab per tabular section
- Fill the "Header Data Path" property for pages containing tabular sections
- Reference fields — maximum width of 27 characters
- Multiline comment fields — width 79, height 3

### 13.4. Fill Checking

- Use the "Fill check" property on form attributes
- Before writing/posting, call `CheckFilling()`:

```bsl
If Not CheckFilling() Then
	Return;
EndIf;
```

### 13.5. Form Commands

- When creating commands that modify data — enable the "Modifies stored data" flag
- This ensures correct modification flag behavior on the form

---

## 14. CODE SMELLS

Checklist of typical problematic code indicators, adapted for BSL/1C. Used when writing and reviewing code.

| # | Smell | Signs | Fix |
|---|---|---|---|
| 1 | **Long Method** | Procedure/function > 100 lines | Extract method: split logical blocks into separate procedures with descriptive names |
| 2 | **Duplicated Code** | Identical or similar fragments in multiple places | Extract to a common module. For queries — parameterize |
| 3 | **Data Clumps** | Same 3+ parameters passed together in multiple methods | Combine into a Structure via constructor function (see 2.8) |
| 4 | **Primitive Obsession** | Strings instead of enums, numeric codes instead of references, string keys instead of attributes | Use `Enum`, `CatalogRef`, `DefinedType` |
| 5 | **Divergent Change** | One module constantly changed for different reasons | Split module: each common module handles one responsibility (SRP) |
| 6 | **Shotgun Surgery** | One business logic change requires edits in 5+ places | Consolidate related logic into one common module |
| 7 | **Feature Envy** | Form module method heavily works with data/methods of another object | Move method to the common module of the object it works with |
| 8 | **Message Chains** | Access through 3+ dot levels: `Object.Attribute.Subordinate.Value` | Get needed data via query or `Common.ObjectAttributeValue()` |
| 9 | **Dead Code** | Commented-out/unused code in non-typical objects | Delete it. History is kept in version control |
| 10 | **Variable Reuse** | One variable stores different values at different method stages | Create a separate variable for each value with a descriptive name |

---

## REFERENCE RESOURCE

When in doubt about a specific pattern or architectural rule — search on ITS:
**https://its.1c.ru/db/v8std**
