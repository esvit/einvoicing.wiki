[einvoicing](../wiki/globals) / PaymentCard

# Class: PaymentCard

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IPaymentCard`](../wiki/Interface.IPaymentCard)\>

## Implements

- [`IPaymentCard`](../wiki/Interface.IPaymentCard)

## Constructors

### new PaymentCard()

> `protected` **new PaymentCard**(`props`): [`PaymentCard`](../wiki/Class.PaymentCard)

#### Parameters

##### props

[`IPaymentCard`](../wiki/Interface.IPaymentCard)

#### Returns

[`PaymentCard`](../wiki/Class.PaymentCard)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IPaymentCard`](../wiki/Interface.IPaymentCard)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L16)

## Accessors

### holder

#### Get Signature

> **get** **holder**(): `string`

Get the card holder name.

##### Returns

`string`

#### Set Signature

> **set** **holder**(`value`): `void`

Set the card holder name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Implementation of

[`IPaymentCard`](../wiki/Interface.IPaymentCard).[`holder`](../wiki/Interface.IPaymentCard#holder)

#### Defined in

[valueObject/PaymentCard.ts:60](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/PaymentCard.ts#L60)

***

### network

#### Get Signature

> **get** **network**(): `string`

Get the card network.

##### Returns

`string`

#### Set Signature

> **set** **network**(`value`): `void`

Set the card network.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Implementation of

[`IPaymentCard`](../wiki/Interface.IPaymentCard).[`network`](../wiki/Interface.IPaymentCard#network)

#### Defined in

[valueObject/PaymentCard.ts:46](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/PaymentCard.ts#L46)

***

### pan

#### Get Signature

> **get** **pan**(): `string`

Get the card PAN.

##### Returns

`string`

#### Set Signature

> **set** **pan**(`value`): `void`

Set the card PAN.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Implementation of

[`IPaymentCard`](../wiki/Interface.IPaymentCard).[`pan`](../wiki/Interface.IPaymentCard#pan)

#### Defined in

[valueObject/PaymentCard.ts:32](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/PaymentCard.ts#L32)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IPaymentCard`](../wiki/Interface.IPaymentCard)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IPaymentCard`](../wiki/Interface.IPaymentCard)

#### Returns

[`IPaymentCard`](../wiki/Interface.IPaymentCard)

#### Defined in

[valueObject/PaymentCard.ts:71](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/PaymentCard.ts#L71)

***

### create()

> `static` **create**(`props`): [`PaymentCard`](../wiki/Class.PaymentCard)

#### Parameters

##### props

[`IPaymentCard`](../wiki/Interface.IPaymentCard)

#### Returns

[`PaymentCard`](../wiki/Class.PaymentCard)

#### Defined in

[valueObject/PaymentCard.ts:25](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/PaymentCard.ts#L25)
