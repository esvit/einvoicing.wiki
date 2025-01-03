[einvoicing](../wiki/globals) / Payment

# Class: Payment

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IPayment`](../wiki/Interface.IPayment)\>

## Constructors

### new Payment()

> `protected` **new Payment**(`props`): [`Payment`](../wiki/Class.Payment)

#### Parameters

##### props

[`IPayment`](../wiki/Interface.IPayment)

#### Returns

[`Payment`](../wiki/Class.Payment)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IPayment`](../wiki/Interface.IPayment)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/base/ValueObject.ts#L16)

## Accessors

### card

#### Get Signature

> **get** **card**(): [`PaymentCard`](../wiki/Class.PaymentCard)

Get the payment card.

##### Returns

[`PaymentCard`](../wiki/Class.PaymentCard)

#### Set Signature

> **set** **card**(`value`): `void`

Set the payment card.

##### Parameters

###### value

[`PaymentCard`](../wiki/Class.PaymentCard)

##### Returns

`void`

#### Defined in

[valueObject/Payment.ts:100](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Payment.ts#L100)

***

### id

#### Get Signature

> **get** **id**(): `string`

Get the payment ID.

##### Returns

`string`

#### Set Signature

> **set** **id**(`value`): `void`

Set the payment ID.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Payment.ts:86](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Payment.ts#L86)

***

### mandate

#### Get Signature

> **get** **mandate**(): [`PaymentMandate`](../wiki/Class.PaymentMandate)

Get the payment mandate.

##### Returns

[`PaymentMandate`](../wiki/Class.PaymentMandate)

#### Set Signature

> **set** **mandate**(`value`): `void`

Set the payment mandate.

##### Parameters

###### value

[`PaymentMandate`](../wiki/Class.PaymentMandate)

##### Returns

`void`

#### Defined in

[valueObject/Payment.ts:128](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Payment.ts#L128)

***

### meansCode

#### Get Signature

> **get** **meansCode**(): `string`

Get the payment means code.

##### Returns

`string`

#### Set Signature

> **set** **meansCode**(`value`): `void`

Set the payment means code.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Payment.ts:58](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Payment.ts#L58)

***

### meansName

#### Get Signature

> **get** **meansName**(): `string`

Get the payment means name.

##### Returns

`string`

#### Set Signature

> **set** **meansName**(`value`): `void`

Set the payment means name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Payment.ts:72](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Payment.ts#L72)

***

### terms

#### Get Signature

> **get** **terms**(): `string`

Get the payment terms.

##### Returns

`string`

#### Set Signature

> **set** **terms**(`value`): `void`

Set the payment terms.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/Payment.ts:44](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Payment.ts#L44)

***

### transfer

#### Get Signature

> **get** **transfer**(): [`PaymentTransfer`](../wiki/Class.PaymentTransfer)

Get the payment transfer.

##### Returns

[`PaymentTransfer`](../wiki/Class.PaymentTransfer)

#### Set Signature

> **set** **transfer**(`value`): `void`

Set the payment transfer.

##### Parameters

###### value

[`PaymentTransfer`](../wiki/Class.PaymentTransfer)

##### Returns

`void`

#### Defined in

[valueObject/Payment.ts:114](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Payment.ts#L114)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IPayment`](../wiki/Interface.IPayment)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IPayment`](../wiki/Interface.IPayment)

#### Returns

[`IPayment`](../wiki/Interface.IPayment)

#### Defined in

[valueObject/Payment.ts:139](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Payment.ts#L139)

***

### create()

> `static` **create**(`props`): [`Payment`](../wiki/Class.Payment)

#### Parameters

##### props

[`IPayment`](../wiki/Interface.IPayment)

#### Returns

[`Payment`](../wiki/Class.Payment)

#### Defined in

[valueObject/Payment.ts:37](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/Payment.ts#L37)
