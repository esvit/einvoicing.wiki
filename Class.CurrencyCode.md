[einvoicing](../wiki/globals) / CurrencyCode

# Class: CurrencyCode

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<\{ `code`: `string`; \}\>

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

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: `object`

#### code

> **code**: `string`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<\{ `code`: `string`; \}\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): `string`

#### Returns

`string`

#### Defined in

[valueObject/CurrencyCode.ts:17](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/valueObject/CurrencyCode.ts#L17)

***

### create()

> `static` **create**(`code`): [`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Parameters

##### code

`string`

#### Returns

[`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Defined in

[valueObject/CurrencyCode.ts:13](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/valueObject/CurrencyCode.ts#L13)
