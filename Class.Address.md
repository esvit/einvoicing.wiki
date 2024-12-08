[einvoicing](../wiki/globals) / Address

# Class: Address

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IAddress`](../wiki/Interface.IAddress)\>

## Constructors

### new Address()

> `protected` **new Address**(`props`): [`Address`](../wiki/Class.Address)

#### Parameters

##### props

[`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`Address`](../wiki/Class.Address)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IAddress`](../wiki/Interface.IAddress)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L16)

## Accessors

### addressLines

#### Get Signature

> **get** **addressLines**(): `string`[]

Get the address lines.

##### Returns

`string`[]

#### Set Signature

> **set** **addressLines**(`value`): `void`

Set the address lines.

##### Parameters

###### value

`string`[]

##### Returns

`void`

#### Defined in

[valueObject/Address.ts:99](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Address.ts#L99)

***

### cityName

#### Get Signature

> **get** **cityName**(): `string`

Get the city name.

##### Returns

`string`

#### Set Signature

> **set** **cityName**(`value`): `void`

Set the city name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Address.ts:57](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Address.ts#L57)

***

### countryCode

#### Get Signature

> **get** **countryCode**(): `string`

Get the country code.

##### Returns

`string`

#### Set Signature

> **set** **countryCode**(`value`): `void`

Set the country code.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Address.ts:29](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Address.ts#L29)

***

### postalZone

#### Get Signature

> **get** **postalZone**(): `string`

Get the postal zone.

##### Returns

`string`

#### Set Signature

> **set** **postalZone**(`value`): `void`

Set the postal zone.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Address.ts:71](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Address.ts#L71)

***

### streetName

#### Get Signature

> **get** **streetName**(): `string`

Get the street name.

##### Returns

`string`

#### Set Signature

> **set** **streetName**(`value`): `void`

Set the street name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Address.ts:85](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Address.ts#L85)

***

### subdivision

#### Get Signature

> **get** **subdivision**(): `string`

Get the subdivision.

##### Returns

`string`

#### Set Signature

> **set** **subdivision**(`value`): `void`

Set the subdivision.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Address.ts:43](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Address.ts#L43)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IAddress`](../wiki/Interface.IAddress)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`IAddress`](../wiki/Interface.IAddress)

#### Defined in

[valueObject/Address.ts:110](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Address.ts#L110)

***

### create()

> `static` **create**(`props`): [`Address`](../wiki/Class.Address)

#### Parameters

##### props

[`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`Address`](../wiki/Class.Address)

#### Defined in

[valueObject/Address.ts:22](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/valueObject/Address.ts#L22)
