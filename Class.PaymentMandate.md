[einvoicing](../wiki/globals) / PaymentMandate

# Class: PaymentMandate

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IPaymentMandate`](../wiki/Interface.IPaymentMandate)\>

## Constructors

### new PaymentMandate()

> `protected` **new PaymentMandate**(`props`): [`PaymentMandate`](../wiki/Class.PaymentMandate)

#### Parameters

##### props

[`IPaymentMandate`](../wiki/Interface.IPaymentMandate)

#### Returns

[`PaymentMandate`](../wiki/Class.PaymentMandate)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IPaymentMandate`](../wiki/Interface.IPaymentMandate)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L16)

## Accessors

### account

#### Get Signature

> **get** **account**(): `string`

Get the debited account.

##### Returns

`string`

#### Set Signature

> **set** **account**(`value`): `void`

Set the debited account.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/PaymentMandate.ts:40](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/PaymentMandate.ts#L40)

***

### reference

#### Get Signature

> **get** **reference**(): `string`

Get the mandate reference.

##### Returns

`string`

#### Set Signature

> **set** **reference**(`value`): `void`

Set the mandate reference.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/PaymentMandate.ts:26](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/PaymentMandate.ts#L26)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IPaymentMandate`](../wiki/Interface.IPaymentMandate)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IPaymentMandate`](../wiki/Interface.IPaymentMandate)

#### Returns

[`IPaymentMandate`](../wiki/Interface.IPaymentMandate)

#### Defined in

[valueObject/PaymentMandate.ts:51](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/PaymentMandate.ts#L51)

***

### create()

> `static` **create**(`props`): [`PaymentMandate`](../wiki/Class.PaymentMandate)

#### Parameters

##### props

[`IPaymentMandate`](../wiki/Interface.IPaymentMandate)

#### Returns

[`PaymentMandate`](../wiki/Class.PaymentMandate)

#### Defined in

[valueObject/PaymentMandate.ts:19](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/PaymentMandate.ts#L19)
