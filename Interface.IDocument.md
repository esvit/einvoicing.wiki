[einvoicing](../wiki/globals) / IDocument

# Interface: IDocument

## Properties

### attachments?

> `optional` **attachments**: [`Attachment`](../wiki/Class.Attachment)[]

#### Defined in

[interface/IDocument.ts:45](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L45)

***

### buyer?

> `optional` **buyer**: [`Party`](../wiki/Class.Party)

#### Defined in

[interface/IDocument.ts:48](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L48)

***

### buyerAccountingReference?

> `optional` **buyerAccountingReference**: `string`

#### Defined in

[interface/IDocument.ts:39](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L39)

***

### buyerReference?

> `optional` **buyerReference**: `string`

#### Defined in

[interface/IDocument.ts:38](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L38)

***

### charges?

> `optional` **charges**: [`AllowanceCharge`](../wiki/Class.AllowanceCharge)[]

#### Defined in

[interface/IDocument.ts:60](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L60)

***

### contractReference?

> `optional` **contractReference**: `string`

#### Defined in

[interface/IDocument.ts:43](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L43)

***

### currency?

> `optional` **currency**: [`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Defined in

[interface/IDocument.ts:37](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L37)

***

### delivery?

> `optional` **delivery**: [`Delivery`](../wiki/Class.Delivery)

#### Defined in

[interface/IDocument.ts:50](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L50)

***

### dueDate?

> `optional` **dueDate**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:34](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L34)

***

### id

> **id**: [`DocumentId`](../wiki/Class.DocumentId)

#### Defined in

[interface/IDocument.ts:32](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L32)

***

### issueDate?

> `optional` **issueDate**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:33](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L33)

***

### lines?

> `optional` **lines**: [`DocumentLine`](../wiki/Class.DocumentLine)[]

#### Defined in

[interface/IDocument.ts:58](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L58)

***

### notes?

> `optional` **notes**: `string`

#### Defined in

[interface/IDocument.ts:36](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L36)

***

### paidAmount?

> `optional` **paidAmount**: `number`

#### Defined in

[interface/IDocument.ts:55](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L55)

***

### payee?

> `optional` **payee**: [`Payee`](../wiki/Class.Payee)

#### Defined in

[interface/IDocument.ts:49](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L49)

***

### payment?

> `optional` **payment**: [`Payment`](../wiki/Class.Payment)

#### Defined in

[interface/IDocument.ts:59](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L59)

***

### periodEnd?

> `optional` **periodEnd**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:53](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L53)

***

### periodStart?

> `optional` **periodStart**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:52](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L52)

***

### precedingInvoiceReference?

> `optional` **precedingInvoiceReference**: [`InvoiceReference`](../wiki/Class.InvoiceReference)[]

#### Defined in

[interface/IDocument.ts:44](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L44)

***

### purchaseOrderReference?

> `optional` **purchaseOrderReference**: `string`

#### Defined in

[interface/IDocument.ts:40](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L40)

***

### roundingAmount?

> `optional` **roundingAmount**: `number`

#### Defined in

[interface/IDocument.ts:56](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L56)

***

### salesOrderReference?

> `optional` **salesOrderReference**: `string`

#### Defined in

[interface/IDocument.ts:41](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L41)

***

### seller?

> `optional` **seller**: [`Party`](../wiki/Class.Party)

#### Defined in

[interface/IDocument.ts:47](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L47)

***

### taxAmount?

> `optional` **taxAmount**: `number`

#### Defined in

[interface/IDocument.ts:65](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L65)

***

### taxCurrency?

> `optional` **taxCurrency**: [`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Defined in

[interface/IDocument.ts:66](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L66)

***

### taxes?

> `optional` **taxes**: [`Tax`](../wiki/Class.Tax)[]

#### Defined in

[interface/IDocument.ts:64](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L64)

***

### taxPointDate?

> `optional` **taxPointDate**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[interface/IDocument.ts:63](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L63)

***

### tenderOrLotReference?

> `optional` **tenderOrLotReference**: `string`

#### Defined in

[interface/IDocument.ts:42](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L42)

***

### type?

> `optional` **type**: [`DocumentType`](../wiki/Class.DocumentType)

#### Defined in

[interface/IDocument.ts:35](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/interface/IDocument.ts#L35)
