[einvoicing](../wiki/globals) / Payment

# Class: Payment

## Extends

- `ValueObject`\<[`IPayment`](../wiki/Interface.IPayment)\>

## Constructors

### new Payment()

> `protected` **new Payment**(`props`): [`Payment`](../wiki/Class.Payment)

#### Parameters

##### props

[`IPayment`](../wiki/Interface.IPayment)

#### Returns

[`Payment`](../wiki/Class.Payment)

#### Inherited from

`ValueObject<IPayment>.constructor`

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IPayment`](../wiki/Interface.IPayment)

#### Inherited from

`ValueObject.props`

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

`ValueObject`\<[`IPayment`](../wiki/Interface.IPayment)\>

#### Returns

`boolean`

#### Inherited from

`ValueObject.equals`

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IPayment`](../wiki/Interface.IPayment)

#### Returns

[`IPayment`](../wiki/Interface.IPayment)

#### Defined in

[valueObject/Payment.ts:42](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/Payment.ts#L42)

***

### create()

> `static` **create**(`props`): [`Payment`](../wiki/Class.Payment)

#### Parameters

##### props

[`IPayment`](../wiki/Interface.IPayment)

#### Returns

[`Payment`](../wiki/Class.Payment)

#### Defined in

[valueObject/Payment.ts:38](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/valueObject/Payment.ts#L38)
