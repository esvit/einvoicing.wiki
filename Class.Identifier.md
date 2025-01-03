[einvoicing](../wiki/globals) / Identifier

# Class: Identifier

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IIdentifier`](../wiki/Interface.IIdentifier)\>

## Constructors

### new Identifier()

> `protected` **new Identifier**(`props`): [`Identifier`](../wiki/Class.Identifier)

#### Parameters

##### props

[`IIdentifier`](../wiki/Interface.IIdentifier)

#### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IIdentifier`](../wiki/Interface.IIdentifier)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/base/ValueObject.ts#L16)

## Accessors

### id

#### Get Signature

> **get** **id**(): `string`

Get the identifier ID.

##### Returns

`string`

#### Set Signature

> **set** **id**(`value`): `void`

Set the identifier ID.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Identifier.ts:24](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Identifier.ts#L24)

***

### scheme

#### Get Signature

> **get** **scheme**(): `string`

Get the identifier scheme.

##### Returns

`string`

#### Set Signature

> **set** **scheme**(`value`): `void`

Set the identifier scheme.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Identifier.ts:38](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Identifier.ts#L38)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IIdentifier`](../wiki/Interface.IIdentifier)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IIdentifier`](../wiki/Interface.IIdentifier)

#### Returns

[`IIdentifier`](../wiki/Interface.IIdentifier)

#### Defined in

[valueObject/Identifier.ts:49](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Identifier.ts#L49)

***

### create()

> `static` **create**(`props`): [`Identifier`](../wiki/Class.Identifier)

#### Parameters

##### props

[`IIdentifier`](../wiki/Interface.IIdentifier)

#### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Defined in

[valueObject/Identifier.ts:17](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/valueObject/Identifier.ts#L17)
