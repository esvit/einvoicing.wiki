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

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IAddress`](../wiki/Interface.IAddress)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L16)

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

[valueObject/Address.ts:98](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Address.ts#L98)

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

[valueObject/Address.ts:56](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Address.ts#L56)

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

[valueObject/Address.ts:28](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Address.ts#L28)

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

[valueObject/Address.ts:70](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Address.ts#L70)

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

[valueObject/Address.ts:84](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Address.ts#L84)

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

[valueObject/Address.ts:42](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Address.ts#L42)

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

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`IAddress`](../wiki/Interface.IAddress)

#### Defined in

[valueObject/Address.ts:109](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Address.ts#L109)

***

### create()

> `static` **create**(`props`): [`Address`](../wiki/Class.Address)

#### Parameters

##### props

[`IAddress`](../wiki/Interface.IAddress)

#### Returns

[`Address`](../wiki/Class.Address)

#### Defined in

[valueObject/Address.ts:21](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Address.ts#L21)
