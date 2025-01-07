[einvoicing](../wiki/globals) / IDocument

# Interface: IDocument

## Properties

### attachments?

> `optional` **attachments**: [`Attachment`](../wiki/Class.Attachment)[]

#### Defined in

[interface/IDocument.ts:54](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L54)

***

### businessProcess?

> `optional` **businessProcess**: `string`

#### Defined in

[interface/IDocument.ts:40](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L40)

***

### buyer?

> `optional` **buyer**: [`Party`](../wiki/Class.Party)

#### Defined in

[interface/IDocument.ts:57](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L57)

***

### buyerAccountingReference?

> `optional` **buyerAccountingReference**: `string`

#### Defined in

[interface/IDocument.ts:47](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L47)

***

### buyerReference?

> `optional` **buyerReference**: `string`

#### Defined in

[interface/IDocument.ts:46](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L46)

***

### charges?

> `optional` **charges**: [`AllowanceCharge`](../wiki/Class.AllowanceCharge)[]

#### Defined in

[interface/IDocument.ts:69](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L69)

***

### contractReference?

> `optional` **contractReference**: [`Identifier`](../wiki/Class.Identifier)

#### Defined in

[interface/IDocument.ts:52](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L52)

***

### currency?

> `optional` **currency**: [`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Defined in

[interface/IDocument.ts:45](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L45)

***

### customizationId?

> `optional` **customizationId**: `string`

#### Defined in

[interface/IDocument.ts:39](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L39)

***

### delivery?

> `optional` **delivery**: [`Delivery`](../wiki/Class.Delivery)

#### Defined in

[interface/IDocument.ts:59](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L59)

***

### dueDate?

> `optional` **dueDate**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:42](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L42)

***

### id

> **id**: [`DocumentId`](../wiki/Class.DocumentId)

#### Defined in

[interface/IDocument.ts:38](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L38)

***

### issueDate?

> `optional` **issueDate**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:41](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L41)

***

### lines?

> `optional` **lines**: [`DocumentLine`](../wiki/Class.DocumentLine)[]

#### Defined in

[interface/IDocument.ts:67](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L67)

***

### notes?

> `optional` **notes**: `string`

#### Defined in

[interface/IDocument.ts:44](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L44)

***

### originatorDocumentReference?

> `optional` **originatorDocumentReference**: [`Identifier`](../wiki/Class.Identifier)

#### Defined in

[interface/IDocument.ts:49](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L49)

***

### paidAmount?

> `optional` **paidAmount**: `number`

#### Defined in

[interface/IDocument.ts:64](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L64)

***

### payee?

> `optional` **payee**: [`Payee`](../wiki/Class.Payee)

#### Defined in

[interface/IDocument.ts:58](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L58)

***

### payment?

> `optional` **payment**: [`Payment`](../wiki/Class.Payment)

#### Defined in

[interface/IDocument.ts:68](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L68)

***

### periodEnd?

> `optional` **periodEnd**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:62](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L62)

***

### periodStart?

> `optional` **periodStart**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:61](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L61)

***

### precedingInvoiceReference?

> `optional` **precedingInvoiceReference**: [`InvoiceReference`](../wiki/Class.InvoiceReference)[]

#### Defined in

[interface/IDocument.ts:53](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L53)

***

### purchaseOrderReference?

> `optional` **purchaseOrderReference**: [`Identifier`](../wiki/Class.Identifier)

#### Defined in

[interface/IDocument.ts:48](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L48)

***

### roundingAmount?

> `optional` **roundingAmount**: `number`

#### Defined in

[interface/IDocument.ts:65](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L65)

***

### salesOrderReference?

> `optional` **salesOrderReference**: `string`

#### Defined in

[interface/IDocument.ts:50](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L50)

***

### seller?

> `optional` **seller**: [`Party`](../wiki/Class.Party)

#### Defined in

[interface/IDocument.ts:56](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L56)

***

### taxAmount?

> `optional` **taxAmount**: `number`

#### Defined in

[interface/IDocument.ts:74](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L74)

***

### taxCurrency?

> `optional` **taxCurrency**: [`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Defined in

[interface/IDocument.ts:75](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L75)

***

### taxes?

> `optional` **taxes**: [`Tax`](../wiki/Class.Tax)[]

#### Defined in

[interface/IDocument.ts:73](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L73)

***

### taxPointDate?

> `optional` **taxPointDate**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:72](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L72)

***

### tenderOrLotReference?

> `optional` **tenderOrLotReference**: `string`

#### Defined in

[interface/IDocument.ts:51](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L51)

***

### type?

> `optional` **type**: [`DocumentType`](../wiki/Class.DocumentType)

#### Defined in

[interface/IDocument.ts:43](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L43)

***

### xmlNamespaces?

> `optional` **xmlNamespaces**: `object`

#### Index Signature

 \[`key`: `string`\]: `string`

#### Defined in

[interface/IDocument.ts:77](https://github.com/esvit/einvoicing/blob/3f0bab9b56839059498decbc906fa19002e3cf73/src/interface/IDocument.ts#L77)
