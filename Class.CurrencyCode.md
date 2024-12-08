[einvoicing](../wiki/globals) / CurrencyCode

# Class: CurrencyCode

## Extends

- `ValueObject`\<\{ `code`: `string`; \}\>

## Constructors

### new CurrencyCode()

> `protected` **new CurrencyCode**(`props`): [`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Parameters

##### props

###### code

`string`

#### Returns

[`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Inherited from

`ValueObject<{ code: string }>.constructor`

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: `object`

#### code

> **code**: `string`

#### Inherited from

`ValueObject.props`

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

`ValueObject`\<\{ `code`: `string`; \}\>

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

[valueObject/CurrencyCode.ts:17](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/CurrencyCode.ts#L17)

***

### create()

> `static` **create**(`code`): [`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Parameters

##### code

`string`

#### Returns

[`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Defined in

[valueObject/CurrencyCode.ts:13](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/CurrencyCode.ts#L13)
