[einvoicing](../wiki/globals) / DateOnly

# Class: DateOnly

## Extends

- `ValueObject`\<\{ `date`: `string`; \}\>

## Constructors

### new DateOnly()

> `protected` **new DateOnly**(`props`): [`DateOnly`](../wiki/Class.DateOnly)

#### Parameters

##### props

###### date

`string`

#### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Inherited from

`ValueObject<{ date: string }>.constructor`

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: `object`

#### date

> **date**: `string`

#### Inherited from

`ValueObject.props`

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

`ValueObject`\<\{ `date`: `string`; \}\>

#### Returns

`boolean`

#### Inherited from

`ValueObject.equals`

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): `string`

#### Returns

`string`

#### Defined in

[valueObject/DateOnly.ts:19](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/DateOnly.ts#L19)

***

### create()

> `static` **create**(`date`): [`DateOnly`](../wiki/Class.DateOnly)

#### Parameters

##### date

`string`

#### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[valueObject/DateOnly.ts:12](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/DateOnly.ts#L12)
