[einvoicing](../wiki/globals) / DateOnly

# Class: DateOnly

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<\{ `date`: `string`; \}\>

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

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: `object`

#### date

> **date**: `string`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<\{ `date`: `string`; \}\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): `string`

#### Returns

`string`

#### Defined in

[valueObject/DateOnly.ts:19](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/DateOnly.ts#L19)

***

### create()

> `static` **create**(`date`): [`DateOnly`](../wiki/Class.DateOnly)

#### Parameters

##### date

`string`

#### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[valueObject/DateOnly.ts:12](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/DateOnly.ts#L12)
