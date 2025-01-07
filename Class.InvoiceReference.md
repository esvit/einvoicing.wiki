[einvoicing](../wiki/globals) / InvoiceReference

# Class: InvoiceReference

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<[`IInvoiceReference`](../wiki/Interface.IInvoiceReference)\>

## Constructors

### new InvoiceReference()

> `protected` **new InvoiceReference**(`props`): [`InvoiceReference`](../wiki/Class.InvoiceReference)

#### Parameters

##### props

[`IInvoiceReference`](../wiki/Interface.IInvoiceReference)

#### Returns

[`InvoiceReference`](../wiki/Class.InvoiceReference)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IInvoiceReference`](../wiki/Interface.IInvoiceReference)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L16)

## Accessors

### id

#### Get Signature

> **get** **id**(): `string`

Get the invoice reference ID.

##### Returns

`string`

#### Set Signature

> **set** **id**(`value`): `void`

Set the invoice reference ID.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[valueObject/InvoiceReference.ts:24](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/InvoiceReference.ts#L24)

***

### issueDate

#### Get Signature

> **get** **issueDate**(): [`DateOnly`](../wiki/Class.DateOnly)

Get the issue date.

##### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Set Signature

> **set** **issueDate**(`value`): `void`

Set the issue date.

##### Parameters

###### value

[`DateOnly`](../wiki/Class.DateOnly)

##### Returns

`void`

#### Defined in

[valueObject/InvoiceReference.ts:38](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/InvoiceReference.ts#L38)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<[`IInvoiceReference`](../wiki/Interface.IInvoiceReference)\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IInvoiceReference`](../wiki/Interface.IInvoiceReference)

#### Returns

[`IInvoiceReference`](../wiki/Interface.IInvoiceReference)

#### Defined in

[valueObject/InvoiceReference.ts:49](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/InvoiceReference.ts#L49)

***

### create()

> `static` **create**(`ref`): [`InvoiceReference`](../wiki/Class.InvoiceReference)

#### Parameters

##### ref

[`IInvoiceReference`](../wiki/Interface.IInvoiceReference)

#### Returns

[`InvoiceReference`](../wiki/Class.InvoiceReference)

#### Defined in

[valueObject/InvoiceReference.ts:17](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/valueObject/InvoiceReference.ts#L17)
