[einvoicing](../wiki/globals) / IDocument

# Interface: IDocument

## Properties

### attachments?

> `optional` **attachments**: [`Attachment`](../wiki/Class.Attachment)[]

#### Defined in

[interface/IDocument.ts:47](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L47)

***

### buyer?

> `optional` **buyer**: [`Party`](../wiki/Class.Party)

#### Defined in

[interface/IDocument.ts:50](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L50)

***

### buyerAccountingReference?

> `optional` **buyerAccountingReference**: `string`

#### Defined in

[interface/IDocument.ts:40](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L40)

***

### buyerReference?

> `optional` **buyerReference**: `string`

#### Defined in

[interface/IDocument.ts:39](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L39)

***

### charges?

> `optional` **charges**: [`AllowanceCharge`](../wiki/Class.AllowanceCharge)[]

#### Defined in

[interface/IDocument.ts:62](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L62)

***

### contractReference?

> `optional` **contractReference**: [`Identifier`](../wiki/Class.Identifier)

#### Defined in

[interface/IDocument.ts:45](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L45)

***

### currency?

> `optional` **currency**: [`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Defined in

[interface/IDocument.ts:38](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L38)

***

### delivery?

> `optional` **delivery**: [`Delivery`](../wiki/Class.Delivery)

#### Defined in

[interface/IDocument.ts:52](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L52)

***

### dueDate?

> `optional` **dueDate**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:35](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L35)

***

### id

> **id**: [`DocumentId`](../wiki/Class.DocumentId)

#### Defined in

[interface/IDocument.ts:33](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L33)

***

### issueDate?

> `optional` **issueDate**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:34](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L34)

***

### lines?

> `optional` **lines**: [`DocumentLine`](../wiki/Class.DocumentLine)[]

#### Defined in

[interface/IDocument.ts:60](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L60)

***

### notes?

> `optional` **notes**: `string`

#### Defined in

[interface/IDocument.ts:37](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L37)

***

### originatorDocumentReference?

> `optional` **originatorDocumentReference**: [`Identifier`](../wiki/Class.Identifier)

#### Defined in

[interface/IDocument.ts:42](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L42)

***

### paidAmount?

> `optional` **paidAmount**: `number`

#### Defined in

[interface/IDocument.ts:57](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L57)

***

### payee?

> `optional` **payee**: [`Payee`](../wiki/Class.Payee)

#### Defined in

[interface/IDocument.ts:51](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L51)

***

### payment?

> `optional` **payment**: [`Payment`](../wiki/Class.Payment)

#### Defined in

[interface/IDocument.ts:61](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L61)

***

### periodEnd?

> `optional` **periodEnd**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:55](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L55)

***

### periodStart?

> `optional` **periodStart**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:54](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L54)

***

### precedingInvoiceReference?

> `optional` **precedingInvoiceReference**: [`InvoiceReference`](../wiki/Class.InvoiceReference)[]

#### Defined in

[interface/IDocument.ts:46](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L46)

***

### purchaseOrderReference?

> `optional` **purchaseOrderReference**: [`Identifier`](../wiki/Class.Identifier)

#### Defined in

[interface/IDocument.ts:41](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L41)

***

### roundingAmount?

> `optional` **roundingAmount**: `number`

#### Defined in

[interface/IDocument.ts:58](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L58)

***

### salesOrderReference?

> `optional` **salesOrderReference**: `string`

#### Defined in

[interface/IDocument.ts:43](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L43)

***

### seller?

> `optional` **seller**: [`Party`](../wiki/Class.Party)

#### Defined in

[interface/IDocument.ts:49](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L49)

***

### taxAmount?

> `optional` **taxAmount**: `number`

#### Defined in

[interface/IDocument.ts:67](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L67)

***

### taxCurrency?

> `optional` **taxCurrency**: [`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Defined in

[interface/IDocument.ts:68](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L68)

***

### taxes?

> `optional` **taxes**: [`Tax`](../wiki/Class.Tax)[]

#### Defined in

[interface/IDocument.ts:66](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L66)

***

### taxPointDate?

> `optional` **taxPointDate**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:65](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L65)

***

### tenderOrLotReference?

> `optional` **tenderOrLotReference**: `string`

#### Defined in

[interface/IDocument.ts:44](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L44)

***

### type?

> `optional` **type**: [`DocumentType`](../wiki/Class.DocumentType)

#### Defined in

[interface/IDocument.ts:36](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L36)

***

### xmlNamespaces?

> `optional` **xmlNamespaces**: `object`

#### Index Signature

 \[`key`: `string`\]: `string`

#### Defined in

[interface/IDocument.ts:70](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/interface/IDocument.ts#L70)
