[einvoicing](../wiki/globals) / Delivery

# Class: Delivery

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IDelivery`](../wiki/Interface.IDelivery)\>

## Implements

- [`IDelivery`](../wiki/Interface.IDelivery)

## Constructors

### new Delivery()

> `protected` **new Delivery**(`props`): [`Delivery`](../wiki/Class.Delivery)

#### Parameters

##### props

[`IDelivery`](../wiki/Interface.IDelivery)

#### Returns

[`Delivery`](../wiki/Class.Delivery)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IDelivery`](../wiki/Interface.IDelivery)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L16)

## Accessors

### address

#### Get Signature

> **get** **address**(): [`Address`](../wiki/Class.Address)

Get the delivery postal address.

##### Returns

[`Address`](../wiki/Class.Address)

#### Set Signature

> **set** **address**(`value`): `void`

Set the delivery postal address.

##### Parameters

###### value

[`Address`](../wiki/Class.Address)

##### Returns

`void`

#### Implementation of

[`IDelivery`](../wiki/Interface.IDelivery).[`address`](../wiki/Interface.IDelivery#address)

#### Defined in

[valueObject/Delivery.ts:80](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Delivery.ts#L80)

***

### date

#### Get Signature

> **get** **date**(): [`DateOnly`](../wiki/Class.DateOnly)

Get the actual delivery date.

##### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Set Signature

> **set** **date**(`value`): `void`

Set the actual delivery date.

##### Parameters

###### value

[`DateOnly`](../wiki/Class.DateOnly)

##### Returns

`void`

#### Implementation of

[`IDelivery`](../wiki/Interface.IDelivery).[`date`](../wiki/Interface.IDelivery#date)

#### Defined in

[valueObject/Delivery.ts:52](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Delivery.ts#L52)

***

### locationId

#### Get Signature

> **get** **locationId**(): [`Identifier`](../wiki/Class.Identifier)

Get the delivery location identifier.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **locationId**(`value`): `void`

Set the delivery location identifier.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Implementation of

[`IDelivery`](../wiki/Interface.IDelivery).[`locationId`](../wiki/Interface.IDelivery#locationid)

#### Defined in

[valueObject/Delivery.ts:66](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Delivery.ts#L66)

***

### name

#### Get Signature

> **get** **name**(): `string`

Get the delivery name.

##### Returns

`string`

#### Set Signature

> **set** **name**(`value`): `void`

Set the delivery name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Implementation of

[`IDelivery`](../wiki/Interface.IDelivery).[`name`](../wiki/Interface.IDelivery#name)

#### Defined in

[valueObject/Delivery.ts:38](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Delivery.ts#L38)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IDelivery`](../wiki/Interface.IDelivery)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IDelivery`](../wiki/Interface.IDelivery)

#### Returns

[`IDelivery`](../wiki/Interface.IDelivery)

#### Defined in

[valueObject/Delivery.ts:91](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Delivery.ts#L91)

***

### create()

> `static` **create**(`props`): [`Delivery`](../wiki/Class.Delivery)

#### Parameters

##### props

[`IDelivery`](../wiki/Interface.IDelivery)

#### Returns

[`Delivery`](../wiki/Class.Delivery)

#### Defined in

[valueObject/Delivery.ts:31](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/Delivery.ts#L31)
