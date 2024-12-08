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

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: [`IInvoiceReference`](../wiki/Interface.IInvoiceReference)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L16)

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

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): [`IInvoiceReference`](../wiki/Interface.IInvoiceReference)

#### Returns

[`IInvoiceReference`](../wiki/Interface.IInvoiceReference)

#### Defined in

[valueObject/InvoiceReference.ts:22](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/InvoiceReference.ts#L22)

***

### create()

> `static` **create**(`ref`): [`InvoiceReference`](../wiki/Class.InvoiceReference)

#### Parameters

##### ref

[`IInvoiceReference`](../wiki/Interface.IInvoiceReference)

#### Returns

[`InvoiceReference`](../wiki/Class.InvoiceReference)

#### Defined in

[valueObject/InvoiceReference.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/valueObject/InvoiceReference.ts#L18)
