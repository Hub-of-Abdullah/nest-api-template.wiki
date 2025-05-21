## ✅ @StringField() — All Supported Properties ##

We can pass any of these properties when using @StringField({...}):

| Property      | Type      | Description                                                                           |
| ------------- | --------- | ------------------------------------------------------------------------------------- |
| `each`        | `boolean` | Validates each item if the property is an array of strings. Enables array validation. |
| `nullable`    | `boolean` | Allows `null` values for the field.                                                   |
| `required`    | `boolean` | Marks the field as required in Swagger docs. Default is `true`.                       |
| `swagger`     | `boolean` | If set to `false`, Swagger docs will exclude this field.                              |
| `minLength`   | `number`  | Minimum length for the string. Default is `1`.                                        |
| `maxLength`   | `number`  | Maximum length for the string.                                                        |
| `toLowerCase` | `boolean` | Transforms the string to lowercase.                                                   |
| `toUpperCase` | `boolean` | Transforms the string to uppercase.                                                   |
| `example`     | `any`     | Example value for Swagger UI.                                                         |
| `description` | `string`  | Description text shown in Swagger UI.                                                 |
| `default`     | `any`     | Default value for Swagger UI.                                                         |
| `enum`        | `any[]`   | Enum values for Swagger UI (if applicable).                                           |
| `title`       | `string`  | Title text for Swagger UI.                                                            |
| `format`      | `string`  | Format hint for Swagger (e.g. `"email"` or `"uuid"`).                                 |
| `pattern`     | `string`  | RegExp pattern for Swagger UI.                                                        |
| `deprecated`  | `boolean` | Marks the field as deprecated in Swagger UI.                                          |
| `readOnly`    | `boolean` | Marks the field as read-only in Swagger UI.                                           |
| `writeOnly`   | `boolean` | Marks the field as write-only in Swagger UI.                                          |

## ✅ @StringFieldOptional() — All Supported Properties ##

Because it wraps @StringField() and just forces required: false, all other properties still work.


| Property      | Type      | Description                                           |
| ------------- | --------- | ----------------------------------------------------- |
| `each`        | `boolean` | Validates each string in an array. Enables `isArray`. |
| `nullable`    | `boolean` | Allows `null` values using `@IsNullable()`            |
| `swagger`     | `boolean` | Hides from Swagger docs if `false`                    |
| `minLength`   | `number`  | Minimum length for string(s)                          |
| `maxLength`   | `number`  | Maximum length for string(s)                          |
| `toLowerCase` | `boolean` | Transforms to lowercase                               |
| `toUpperCase` | `boolean` | Transforms to uppercase                               |
| `description` | `string`  | Swagger description                                   |
| `example`     | `any`     | Example shown in Swagger                              |
| `default`     | `any`     | Default value for Swagger                             |
| `enum`        | `any[]`   | Enum values for Swagger UI                            |
| `format`      | `string`  | Swagger format (e.g. `email`, `uuid`)                 |
| `title`       | `string`  | Swagger title                                         |
| `pattern`     | `string`  | Swagger RegExp pattern                                |
| `deprecated`  | `boolean` | Swagger deprecation flag                              |
| `readOnly`    | `boolean` | Swagger readOnly flag                                 |
| `writeOnly`   | `boolean` | Swagger writeOnly flag                                |


## ✅ @NumberField() — All Supported Properties ##


We can pass any of these properties when using @NumberField({...}):

| **Property**  | **Type**  | **Category**    | **Description**                                         |
| ------------- | --------- | --------------- | ------------------------------------------------------- |
| `nullable`    | `boolean` | Validation      | Allows `null` values (`@IsNullable`)                    |
| `each`        | `boolean` | Validation      | Apply validation to each item in an array               |
| `int`         | `boolean` | Validation      | Use `@IsInt` instead of `@IsNumber`                     |
| `min`         | `number`  | Validation      | Minimum value (`@Min`)                                  |
| `max`         | `number`  | Validation      | Maximum value (`@Max`)                                  |
| `isPositive`  | `boolean` | Validation      | Value must be positive (`@IsPositive`)                  |
| `swagger`     | `boolean` | Swagger Control | Disable Swagger metadata if `false`                     |
| `required`    | `boolean` | Swagger         | Marks property as required in Swagger (default: `true`) |
| `description` | `string`  | Swagger         | Field description shown in Swagger UI                   |
| `example`     | `any`     | Swagger         | Example value displayed in Swagger                      |
| `default`     | `any`     | Swagger         | Default value shown in Swagger                          |
| `enum`        | `any[]`   | Swagger         | List of allowed values (enum)                           |
| `format`      | `string`  | Swagger         | Data format (e.g., `int64`)                             |
| `title`       | `string`  | Swagger         | Title for the field                                     |
| `deprecated`  | `boolean` | Swagger         | Marks the field as deprecated                           |
| `readOnly`    | `boolean` | Swagger         | Marks the field as read-only                            |
| `writeOnly`   | `boolean` | Swagger         | Marks the field as write-only                           |


## ✅ @NumberFieldOptional() — All Supported Properties ##

Because it wraps @NumberField() and just forces required: false, all other properties still work.

| **Property**  | **Type**  | **Category**    | **Description**                                 |
| ------------- | --------- | --------------- | ----------------------------------------------- |
| `nullable`    | `boolean` | Validation      | Allows `null` values using `@IsNullable`        |
| `each`        | `boolean` | Validation      | Applies validations to each item in an array    |
| `int`         | `boolean` | Validation      | If `true`, uses `@IsInt`; otherwise `@IsNumber` |
| `min`         | `number`  | Validation      | Minimum numeric value (`@Min`)                  |
| `max`         | `number`  | Validation      | Maximum numeric value (`@Max`)                  |
| `isPositive`  | `boolean` | Validation      | Ensures the number is positive (`@IsPositive`)  |
| `swagger`     | `boolean` | Swagger Control | Disables Swagger metadata if set to `false`     |
| `description` | `string`  | Swagger         | Field description shown in Swagger UI           |
| `example`     | `any`     | Swagger         | Example value shown in Swagger UI               |
| `default`     | `any`     | Swagger         | Default value for the field                     |
| `enum`        | `any[]`   | Swagger         | Allowed values (enum)                           |
| `format`      | `string`  | Swagger         | Format hint (e.g., `int32`, `int64`, etc.)      |
| `title`       | `string`  | Swagger         | Title for the property in Swagger               |
| `deprecated`  | `boolean` | Swagger         | Marks the field as deprecated in Swagger        |
| `readOnly`    | `boolean` | Swagger         | Field is marked as read-only                    |
| `writeOnly`   | `boolean` | Swagger         | Field is marked as write-only                   |

## ✅ @PasswordField() — All Supported Properties ##


We can pass any of these properties when using @PasswordField({...}):

| **Property**  | **Type**  | **Category** | **Description**                                    |
| ------------- | --------- | ------------ | -------------------------------------------------- |
| `nullable`    | `boolean` | Validation   | Allows the value to be `null` (`@IsNullable`)      |
| `each`        | `boolean` | Validation   | Applies validators to each item in an array        |
| `required`    | `boolean` | Swagger      | Indicates if the field is required in Swagger docs |
| `description` | `string`  | Swagger      | Description used in Swagger documentation          |
| `example`     | `any`     | Swagger      | Example value for Swagger docs                     |
| `enum`        | `object`  | Swagger      | Enum options for the field in Swagger              |
| `default`     | `any`     | Swagger      | Default value for the field                        |
| `minLength`   | `number`  | Validation   | Minimum string length (default `6`)                |
| `maxLength`   | `number`  | Validation   | Maximum string length                              |
| `toLowerCase` | `boolean` | Transformer  | Converts the string to lowercase                   |
| `toUpperCase` | `boolean` | Transformer  | Converts the string to uppercase                   |
| `swagger`     | `boolean` | Swagger      | If `false`, disables `@ApiProperty` metadata       |


## ✅ @PasswordFieldOptional() — All Supported Properties ##

Because it wraps @PasswordFieldOptional() and just forces required: false, all other properties still work.

| **Property**  | **Type**  | **Category** | **Description**                               |
| ------------- | --------- | ------------ | --------------------------------------------- |
| `nullable`    | `boolean` | Validation   | Allows the value to be `null` (`@IsNullable`) |
| `each`        | `boolean` | Validation   | Applies validators to each item in an array   |
| `description` | `string`  | Swagger      | Description used in Swagger documentation     |
| `example`     | `any`     | Swagger      | Example value for Swagger docs                |
| `enum`        | `object`  | Swagger      | Enum options for the field in Swagger         |
| `default`     | `any`     | Swagger      | Default value for the field                   |
| `minLength`   | `number`  | Validation   | Minimum string length (default `6`)           |
| `maxLength`   | `number`  | Validation   | Maximum string length                         |
| `toLowerCase` | `boolean` | Transformer  | Converts the string to lowercase              |
| `toUpperCase` | `boolean` | Transformer  | Converts the string to uppercase              |
| `swagger`     | `boolean` | Swagger      | If `false`, disables `@ApiProperty` metadata  |



## ✅ @BooleanField() — All Supported Properties ##


We can pass any of these properties when using @BooleanField({...}):

| **Property**  | **Type**  | **Category** | **Description**                                                     |
| ------------- | --------- | ------------ | ------------------------------------------------------------------- |
| `nullable`    | `boolean` | Validation   | Allows `null` as a valid value (`@IsNullable`)                      |
| `required`    | `boolean` | Swagger      | Indicates if the field is required in Swagger docs (`@ApiProperty`) |
| `description` | `string`  | Swagger      | Description for the field in Swagger docs                           |
| `example`     | `any`     | Swagger      | Example value shown in Swagger UI                                   |
| `enum`        | `object`  | Swagger      | Enum values allowed for the boolean field                           |
| `default`     | `any`     | Swagger      | Default value shown in Swagger                                      |
| `swagger`     | `boolean` | Swagger      | If `false`, disables `@ApiProperty()` metadata                      |


## ✅ @BooleanFieldOptional() — All Supported Properties ##

Because it wraps @BooleanFieldOptional() and just forces required: false, all other properties still work.

| **Property**  | **Type**  | **Category** | **Description**                                                           |
| ------------- | --------- | ------------ | ------------------------------------------------------------------------- |
| `nullable`    | `boolean` | Validation   | Allows `null` as a valid value (`@IsNullable`)                            |
| `description` | `string`  | Swagger      | Description for the field in Swagger docs                                 |
| `example`     | `any`     | Swagger      | Example value shown in Swagger UI                                         |
| `enum`        | `object`  | Swagger      | Enum values allowed for the boolean field                                 |
| `default`     | `any`     | Swagger      | Default value shown in Swagger                                            |
| `swagger`     | `boolean` | Swagger      | If `false`, disables `@ApiProperty()` metadata                            |
| `each`        | `boolean` | Validation   | Included due to `IsOptional({ each })`, even though it may not apply here |

## ✅ @EmailField() — All Supported Properties ##


We can pass any of these properties when using @EmailField({...}):

| **Property**  | **Type**  | **Category**   | **Description**                                                     |
| ------------- | --------- | -------------- | ------------------------------------------------------------------- |
| `nullable`    | `boolean` | Validation     | Allows `null` as a valid value (`@IsNullable`)                      |
| `required`    | `boolean` | Swagger        | Indicates if the field is required in Swagger docs (`@ApiProperty`) |
| `description` | `string`  | Swagger        | Description for the field in Swagger docs                           |
| `example`     | `any`     | Swagger        | Example value shown in Swagger UI                                   |
| `enum`        | `object`  | Swagger        | Enum values allowed for the email field                             |
| `default`     | `any`     | Swagger        | Default value shown in Swagger                                      |
| `swagger`     | `boolean` | Swagger        | If `false`, disables `@ApiProperty()` metadata                      |
| `minLength`   | `number`  | Validation     | Minimum length for the email (via `StringField`)                    |
| `maxLength`   | `number`  | Validation     | Maximum length for the email (via `StringField`)                    |
| `toLowerCase` | `boolean` | Transformation | Converts the email to lowercase before validation                   |
| `toUpperCase` | `boolean` | Transformation | Converts the email to uppercase (if specified in options)           |
| `each`        | `boolean` | Validation     | Enables validation for each item if the field is an array           |



## ✅ @EmailFieldOptional() — All Supported Properties ##

Because it wraps @EmailFieldOptional() and just forces required: false, all other properties still work.

| **Property**  | **Type**  | **Category**   | **Description**                                           |
| ------------- | --------- | -------------- | --------------------------------------------------------- |
| `nullable`    | `boolean` | Validation     | Allows `null` as a valid value (`@IsNullable`)            |
| `description` | `string`  | Swagger        | Description for the field in Swagger docs                 |
| `example`     | `any`     | Swagger        | Example value shown in Swagger UI                         |
| `enum`        | `object`  | Swagger        | Enum values allowed for the email field                   |
| `default`     | `any`     | Swagger        | Default value shown in Swagger                            |
| `swagger`     | `boolean` | Swagger        | If `false`, disables `@ApiProperty()` metadata            |
| `minLength`   | `number`  | Validation     | Minimum length for the email (via `StringField`)          |
| `maxLength`   | `number`  | Validation     | Maximum length for the email (via `StringField`)          |
| `toLowerCase` | `boolean` | Transformation | Converts the email to lowercase before validation         |
| `toUpperCase` | `boolean` | Transformation | Converts the email to uppercase (if specified in options) |
| `each`        | `boolean` | Validation     | Enables validation for each item if the field is an array |


## ✅ @PhoneField() — All Supported Properties ##


We can pass any of these properties when using @PhoneField({...}):

| **Property**  | **Type**  | **Category**   | **Description**                                                    |
| ------------- | --------- | -------------- | ------------------------------------------------------------------ |
| `nullable`    | `boolean` | Validation     | Allows `null` as a valid value (`@IsNullable`)                     |
| `required`    | `boolean` | Swagger        | Whether the field is required in Swagger docs (defaults to `true`) |
| `description` | `string`  | Swagger        | Description text shown in Swagger UI                               |
| `example`     | `any`     | Swagger        | Example value shown in Swagger UI                                  |
| `enum`        | `object`  | Swagger        | Enum values allowed for this field                                 |
| `default`     | `any`     | Swagger        | Default value shown in Swagger UI                                  |
| `swagger`     | `boolean` | Swagger        | If `false`, disables Swagger documentation (`@ApiProperty`)        |
| `minLength`   | `number`  | Validation     | Minimum character length for the phone string (via `StringField`)  |
| `maxLength`   | `number`  | Validation     | Maximum character length for the phone string (via `StringField`)  |
| `toLowerCase` | `boolean` | Transformation | Converts input to lowercase (via `StringField`)                    |
| `toUpperCase` | `boolean` | Transformation | Converts input to uppercase (via `StringField`)                    |
| `each`        | `boolean` | Validation     | If true, applies validation to each element of an array            |




## ✅ @UUIDField() — All Supported Properties ##


We can pass any of these properties when using @UUIDField({...}):

| **Property**  | **Type**  | **Category** | **Description**                                                    |
| ------------- | --------- | ------------ | ------------------------------------------------------------------ |
| `nullable`    | `boolean` | Validation   | Allows `null` as a valid value (`@IsNullable()`)                   |
| `required`    | `boolean` | Swagger      | Whether the field is required in Swagger docs (defaults to `true`) |
| `description` | `string`  | Swagger      | Description text shown in Swagger UI                               |
| `example`     | `any`     | Swagger      | Example value shown in Swagger UI                                  |
| `enum`        | `object`  | Swagger      | Enum values allowed for this field                                 |
| `default`     | `any`     | Swagger      | Default value shown in Swagger UI                                  |
| `swagger`     | `boolean` | Swagger      | If `false`, disables Swagger documentation (`@ApiProperty`)        |
| `each`        | `boolean` | Validation   | If true, applies validation to each element of an array            |



## ✅ @UUIDFieldOptional() — All Supported Properties ##

Because it wraps @UUIDFieldOptional() and just forces required: false, all other properties still work.

| **Property**  | **Type**  | **Category** | **Description**                                         |
| ------------- | --------- | ------------ | ------------------------------------------------------- |
| `nullable`    | `boolean` | Validation   | Allows `null` as a valid value                          |
| `description` | `string`  | Swagger      | Description text shown in Swagger UI                    |
| `example`     | `any`     | Swagger      | Example value shown in Swagger UI                       |
| `enum`        | `object`  | Swagger      | Enum values allowed for this field                      |
| `default`     | `any`     | Swagger      | Default value shown in Swagger UI                       |
| `swagger`     | `boolean` | Swagger      | If `false`, disables Swagger documentation              |
| `each`        | `boolean` | Validation   | If true, applies validation to each element of an array |



## ✅ @URLField() — All Supported Properties ##


We can pass any of these properties when using @URLField({...}):



| Property   | Type    | Category          | Description                                                                                                                     |
| ---------- | ------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `nullable` | boolean | Validation Option | Allows the field value to be `null` if true.                                                                                    |
| `each`     | boolean | Validation Option | Apply validation rules to each element if the field is an array.                                                                |
| `required` | boolean | Validation Option | Indicates if the field is required; used indirectly, default assumed true if omitted.                                           |
| *others*   | various | API / Validation  | Other properties from `ApiPropertyOptions` and `IStringFieldOptions` excluding `type`, passed to decorators like `StringField`. |



## ✅ @URLFieldOptional() — All Supported Properties ##

Because it wraps @URLFieldOptional() and just forces required: false, all other properties still work.

| Property   | Type    | Category          | Description                                                                                                       |
| ---------- | ------- | ----------------- | ----------------------------------------------------------------------------------------------------------------- |
| `each`     | boolean | Validation Option | Apply validation rules to each element if the field is an array.                                                  |
| `required` | boolean | Validation Option | Forced to `false` internally, marks the field as optional.                                                        |
| `nullable` | boolean | Validation Option | Passed down to `URLField`, allows null if true.                                                                   |
| *others*   | various | API / Validation  | Other properties from `ApiPropertyOptions` and `IStringFieldOptions` excluding `type`, passed down to `URLField`. |



## ✅ @DateField() — All Supported Properties ##


We can pass any of these properties when using @DateField({...}):

| Property    | Type    | Category   | Description                                                     |
| ----------- | ------- | ---------- | --------------------------------------------------------------- |
| nullable    | boolean | Validation | Allows null as a valid value (adds `@IsNullable()`).            |
| each        | boolean | Validation | Validates each item in an array (for example, `date[]`).        |
| description | string  | Swagger    | Description displayed in Swagger/OpenAPI docs.                  |
| example     | any     | Swagger    | Example value shown in Swagger UI (e.g., sample date).          |
| enum        | any\[]  | Swagger    | Allowed enum values for the date field.                         |
| default     | any     | Swagger    | Default value for the date field in Swagger.                    |
| deprecated  | boolean | Swagger    | Marks the field as deprecated in Swagger.                       |
| readOnly    | boolean | Swagger    | Restricts the field to read-only in Swagger.                    |
| writeOnly   | boolean | Swagger    | Restricts the field to write-only in Swagger.                   |
| required    | boolean | Swagger    | Marks the field as required. Defaults to `true` in `DateField`. |
| name        | string  | Swagger    | Overrides the property name in Swagger docs.                    |



## ✅ @DateFieldOptional() — All Supported Properties ##

Because it wraps @DateFieldOptional() and just forces required: false, all other properties still work.

| Property    | Type    | Category   | Description                                                              |
| ----------- | ------- | ---------- | ------------------------------------------------------------------------ |
| nullable    | boolean | Validation | Allows null as a valid value (adds `@IsNullable()`).                     |
| each        | boolean | Validation | Validates each item in an array (for example, `date[]`).                 |
| description | string  | Swagger    | Description displayed in Swagger/OpenAPI docs.                           |
| example     | any     | Swagger    | Example value shown in Swagger UI (e.g., sample date).                   |
| enum        | any\[]  | Swagger    | Allowed enum values for the date field.                                  |
| default     | any     | Swagger    | Default value for the date field in Swagger.                             |
| deprecated  | boolean | Swagger    | Marks the field as deprecated in Swagger.                                |
| readOnly    | boolean | Swagger    | Restricts the field to read-only in Swagger.                             |
| writeOnly   | boolean | Swagger    | Restricts the field to write-only in Swagger.                            |
| required    | boolean | Swagger    | Marks the field as required. Defaults to `false` in `DateFieldOptional`. |
| name        | string  | Swagger    | Overrides the property name in Swagger docs.                             |

**
Notes:**
* Both share the same supported properties except required defaults differ (true in DateField, false in DateFieldOptional).

* each controls validation for arrays.

* Swagger options are passed via restOptions to ApiProperty.

* Validation decorators like IsDate(), IsNullable(), NotEquals(null) are always applied according to nullable and each.


## ✅ @EnumField() — All Supported Properties ##


We can pass any of these properties when using @EnumField({...}):


| Property    | Type    | Category   | Description                                                     |
| ----------- | ------- | ---------- | --------------------------------------------------------------- |
| nullable    | boolean | Validation | Allows null as a valid value (adds `@IsNullable()`).            |
| each        | boolean | Validation | Validates each item in an array (e.g., enum array).             |
| enumName    | string  | Swagger    | Overrides the enum name in Swagger/OpenAPI documentation.       |
| description | string  | Swagger    | Description displayed in Swagger/OpenAPI docs.                  |
| example     | any     | Swagger    | Example value shown in Swagger UI.                              |
| default     | any     | Swagger    | Default value for the enum in Swagger docs.                     |
| deprecated  | boolean | Swagger    | Marks the field as deprecated in Swagger.                       |
| readOnly    | boolean | Swagger    | Restricts the field to read-only in Swagger.                    |
| writeOnly   | boolean | Swagger    | Restricts the field to write-only in Swagger.                   |
| required    | boolean | Swagger    | Marks the field as required. Defaults to `true` in `EnumField`. |
| name        | string  | Swagger    | Overrides the property name in Swagger docs.                    |



## ✅ @EnumFieldOptional() — All Supported Properties ##

Because it wraps @EnumFieldOptional() and just forces required: false, all other properties still work.

| Property    | Type    | Category   | Description                                                              |
| ----------- | ------- | ---------- | ------------------------------------------------------------------------ |
| nullable    | boolean | Validation | Allows null as a valid value (adds `@IsNullable()`).                     |
| each        | boolean | Validation | Validates each item in an array (e.g., enum array).                      |
| enumName    | string  | Swagger    | Overrides the enum name in Swagger/OpenAPI documentation.                |
| description | string  | Swagger    | Description displayed in Swagger/OpenAPI docs.                           |
| example     | any     | Swagger    | Example value shown in Swagger UI.                                       |
| default     | any     | Swagger    | Default value for the enum in Swagger docs.                              |
| deprecated  | boolean | Swagger    | Marks the field as deprecated in Swagger.                                |
| readOnly    | boolean | Swagger    | Restricts the field to read-only in Swagger.                             |
| writeOnly   | boolean | Swagger    | Restricts the field to write-only in Swagger.                            |
| required    | boolean | Swagger    | Marks the field as required. Defaults to `false` in `EnumFieldOptional`. |
| name        | string  | Swagger    | Overrides the property name in Swagger docs.                             |


**Notes:**
* Both share the same set of supported properties.

* required defaults differ (true for EnumField, false for EnumFieldOptional).

* each indicates whether the property is an array.

* enumName is a Swagger/OpenAPI-specific override for enum display.

* Validation decorators: IsEnum(), IsNullable(), NotEquals(null) applied based on options.

* Swagger decorator ApiProperty includes enum, enumName, isArray, and other options.

## ✅ @ClassField() — All Supported Properties ##


We can pass any of these properties when using @ClassField({...}):



| Property    | Type    | Category   | Description                                                                                 |
| ----------- | ------- | ---------- | ------------------------------------------------------------------------------------------- |
| nullable    | boolean | Validation | Allows null as a valid value (adds `@IsNullable()`).                                        |
| each        | boolean | Validation | Validates each item in an array (e.g., array of nested classes).                            |
| required    | boolean | Validation | Marks the field as required. Defaults to `true`. If `false`, `@IsDefined()` is not applied. |
| description | string  | Swagger    | Description displayed in Swagger/OpenAPI docs.                                              |
| example     | any     | Swagger    | Example value shown in Swagger UI.                                                          |
| default     | any     | Swagger    | Default value for the field in Swagger docs.                                                |
| deprecated  | boolean | Swagger    | Marks the field as deprecated in Swagger.                                                   |
| readOnly    | boolean | Swagger    | Restricts the field to read-only in Swagger.                                                |
| writeOnly   | boolean | Swagger    | Restricts the field to write-only in Swagger.                                               |
| name        | string  | Swagger    | Overrides the property name in Swagger docs.                                                |


## ✅ @ClassFieldOptional() — All Supported Properties ##

Because it wraps @ClassFieldOptional() and just forces required: false, all other properties still work.


| Property    | Type    | Category   | Description                                                               |
| ----------- | ------- | ---------- | ------------------------------------------------------------------------- |
| nullable    | boolean | Validation | Allows null as a valid value (adds `@IsNullable()`).                      |
| each        | boolean | Validation | Validates each item in an array (e.g., array of nested classes).          |
| description | string  | Swagger    | Description displayed in Swagger/OpenAPI docs.                            |
| example     | any     | Swagger    | Example value shown in Swagger UI.                                        |
| default     | any     | Swagger    | Default value for the field in Swagger docs.                              |
| deprecated  | boolean | Swagger    | Marks the field as deprecated in Swagger.                                 |
| readOnly    | boolean | Swagger    | Restricts the field to read-only in Swagger.                              |
| writeOnly   | boolean | Swagger    | Restricts the field to write-only in Swagger.                             |
| required    | boolean | Swagger    | Marks the field as required. Defaults to `false` in `ClassFieldOptional`. |
| name        | string  | Swagger    | Overrides the property name in Swagger docs.                              |


## ✅ @ObjectIdField() — All Supported Properties ##


We can pass any of these properties when using @ClassField({...}):

| Property    | Type    | Category   | Description                                                                           |
| ----------- | ------- | ---------- | ------------------------------------------------------------------------------------- |
| nullable    | boolean | Validation | Allows null as a valid value (adds `@IsNullable()`).                                  |
| each        | boolean | Validation | Validates each item in an array (e.g., array of Mongo IDs).                           |
| swagger     | boolean | Swagger    | If set to `false`, disables Swagger documentation for this field. Defaults to `true`. |
| required    | boolean | Swagger    | Marks the field as required in Swagger. Defaults to `true`.                           |
| description | string  | Swagger    | Description displayed in Swagger/OpenAPI docs.                                        |
| example     | any     | Swagger    | Example value shown in Swagger UI.                                                    |
| default     | any     | Swagger    | Default value for the field in Swagger docs.                                          |
| deprecated  | boolean | Swagger    | Marks the field as deprecated in Swagger.                                             |
| readOnly    | boolean | Swagger    | Restricts the field to read-only in Swagger.                                          |
| writeOnly   | boolean | Swagger    | Restricts the field to write-only in Swagger.                                         |
| name        | string  | Swagger    | Overrides the property name in Swagger docs.                                          |