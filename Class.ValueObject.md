[einvoicing](../wiki/globals) / ValueObject

# Class: `abstract` ValueObject\<T\>

## Extended by

- [`Address`](../wiki/Class.Address)
- [`AllowanceCharge`](../wiki/Class.AllowanceCharge)
- [`Attachment`](../wiki/Class.Attachment)
- [`Attribute`](../wiki/Class.Attribute)
- [`BinaryObject`](../wiki/Class.BinaryObject)
- [`CurrencyCode`](../wiki/Class.CurrencyCode)
- [`DateOnly`](../wiki/Class.DateOnly)
- [`Delivery`](../wiki/Class.Delivery)
- [`DocumentType`](../wiki/Class.DocumentType)
- [`Identifier`](../wiki/Class.Identifier)
- [`InvoiceReference`](../wiki/Class.InvoiceReference)
- [`Party`](../wiki/Class.Party)
- [`Payee`](../wiki/Class.Payee)
- [`Payment`](../wiki/Class.Payment)
- [`PaymentCard`](../wiki/Class.PaymentCard)
- [`PaymentMandate`](../wiki/Class.PaymentMandate)
- [`PaymentTransfer`](../wiki/Class.PaymentTransfer)

## Type Parameters

• **T** *extends* `ValueObjectProps`

## Constructors

### new ValueObject()

> `protected` **new ValueObject**\<`T`\>(`props`): [`ValueObject`](../wiki/Class.ValueObject)\<`T`\>

#### Parameters

##### props

`T`

#### Returns

[`ValueObject`](../wiki/Class.ValueObject)\<`T`\>

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: `T`

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<`T`\>

#### Returns

`boolean`

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/ValueObject.ts#L22)
