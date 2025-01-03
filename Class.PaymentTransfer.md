[einvoicing](../wiki/globals) / PaymentTransfer

# Class: PaymentTransfer

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IPaymentTransfer`](../wiki/Interface.IPaymentTransfer)\>

## Constructors

### new PaymentTransfer()

> `protected` **new PaymentTransfer**(`props`): [`PaymentTransfer`](../wiki/Class.PaymentTransfer)

#### Parameters

##### props

[`IPaymentTransfer`](../wiki/Interface.IPaymentTransfer)

#### Returns

[`PaymentTransfer`](../wiki/Class.PaymentTransfer)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IPaymentTransfer`](../wiki/Interface.IPaymentTransfer)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/base/ValueObject.ts#L16)

## Accessors

### account

#### Get Signature

> **get** **account**(): `string`

Get the receiving account ID.

##### Returns

`string`

#### Set Signature

> **set** **account**(`value`): `void`

Set the receiving account ID.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/PaymentTransfer.ts:30](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/PaymentTransfer.ts#L30)

***

### name

#### Get Signature

> **get** **name**(): `string`

Get the receiving account name.

##### Returns

`string`

#### Set Signature

> **set** **name**(`value`): `void`

Set the receiving account name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/PaymentTransfer.ts:44](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/PaymentTransfer.ts#L44)

***

### provider

#### Get Signature

> **get** **provider**(): [`Identifier`](../wiki/Class.Identifier)

Get the service provider ID.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **provider**(`value`): `void`

Set the service provider ID.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Defined in

[valueObject/PaymentTransfer.ts:58](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/PaymentTransfer.ts#L58)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IPaymentTransfer`](../wiki/Interface.IPaymentTransfer)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IPaymentTransfer`](../wiki/Interface.IPaymentTransfer)

#### Returns

[`IPaymentTransfer`](../wiki/Interface.IPaymentTransfer)

#### Defined in

[valueObject/PaymentTransfer.ts:69](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/PaymentTransfer.ts#L69)

***

### create()

> `static` **create**(`props`): [`PaymentTransfer`](../wiki/Class.PaymentTransfer)

#### Parameters

##### props

[`IPaymentTransfer`](../wiki/Interface.IPaymentTransfer)

#### Returns

[`PaymentTransfer`](../wiki/Class.PaymentTransfer)

#### Defined in

[valueObject/PaymentTransfer.ts:23](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/valueObject/PaymentTransfer.ts#L23)
