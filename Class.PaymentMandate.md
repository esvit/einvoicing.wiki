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

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IPaymentMandate`](../wiki/Interface.IPaymentMandate)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/ValueObject.ts#L16)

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

[valueObject/PaymentMandate.ts:41](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/valueObject/PaymentMandate.ts#L41)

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

[valueObject/PaymentMandate.ts:27](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/valueObject/PaymentMandate.ts#L27)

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

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IPaymentMandate`](../wiki/Interface.IPaymentMandate)

#### Returns

[`IPaymentMandate`](../wiki/Interface.IPaymentMandate)

#### Defined in

[valueObject/PaymentMandate.ts:52](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/valueObject/PaymentMandate.ts#L52)

***

### create()

> `static` **create**(`props`): [`PaymentMandate`](../wiki/Class.PaymentMandate)

#### Parameters

##### props

[`IPaymentMandate`](../wiki/Interface.IPaymentMandate)

#### Returns

[`PaymentMandate`](../wiki/Class.PaymentMandate)

#### Defined in

[valueObject/PaymentMandate.ts:20](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/valueObject/PaymentMandate.ts#L20)
