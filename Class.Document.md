[einvoicing](../wiki/globals) / Document

# Class: Document

## Extends

- [`Entity`](../wiki/Class.Entity)\<[`IDocument`](../wiki/Interface.IDocument), `string`, [`DocumentId`](../wiki/Class.DocumentId)\>

## Constructors

### new Document()

> `protected` **new Document**(`props`, `id`?): [`Document`](../wiki/Class.Document)

#### Parameters

##### props

[`IDocument`](../wiki/Interface.IDocument)

##### id?

`string` | [`DocumentId`](../wiki/Class.DocumentId)

#### Returns

[`Document`](../wiki/Class.Document)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`constructor`](../wiki/Class.Entity#constructors)

#### Defined in

[base/Entity.ts:20](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L20)

## Properties

### \_documentType

> `protected` **\_documentType**: `DocumentTypes`

#### Defined in

[entity/Document.ts:27](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L27)

***

### \_id

> `protected` `readonly` **\_id**: [`DocumentId`](../wiki/Class.DocumentId)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`_id`](../wiki/Class.Entity#_id)

#### Defined in

[base/Entity.ts:17](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L17)

***

### \_ruleset

> `protected` **\_ruleset**: [`AbstractRuleset`](../wiki/Class.AbstractRuleset)

#### Defined in

[entity/Document.ts:26](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L26)

***

### props

> `protected` **props**: [`IDocument`](../wiki/Interface.IDocument)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`props`](../wiki/Class.Entity#props-1)

#### Defined in

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L18)

## Accessors

### attachments

#### Get Signature

> **get** **attachments**(): [`Attachment`](../wiki/Class.Attachment)[]

Get the attachments.

##### Returns

[`Attachment`](../wiki/Class.Attachment)[]

#### Set Signature

> **set** **attachments**(`value`): `void`

Set the attachments.

##### Parameters

###### value

[`Attachment`](../wiki/Class.Attachment)[]

##### Returns

`void`

#### Defined in

[entity/Document.ts:259](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L259)

***

### buyer

#### Get Signature

> **get** **buyer**(): [`Party`](../wiki/Class.Party)

Get the buyer.

##### Returns

[`Party`](../wiki/Class.Party)

#### Set Signature

> **set** **buyer**(`value`): `void`

Set the buyer.

##### Parameters

###### value

[`Party`](../wiki/Class.Party)

##### Returns

`void`

#### Defined in

[entity/Document.ts:287](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L287)

***

### buyerAccountingReference

#### Get Signature

> **get** **buyerAccountingReference**(): `string`

Get the buyer accounting reference.

##### Returns

`string`

#### Set Signature

> **set** **buyerAccountingReference**(`value`): `void`

Set the buyer accounting reference.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/Document.ts:161](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L161)

***

### buyerReference

#### Get Signature

> **get** **buyerReference**(): `string`

Get the buyer reference.

##### Returns

`string`

#### Set Signature

> **set** **buyerReference**(`value`): `void`

Set the buyer reference.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/Document.ts:147](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L147)

***

### charges

#### Get Signature

> **get** **charges**(): [`AllowanceCharge`](../wiki/Class.AllowanceCharge)[]

Get the charges.

##### Returns

[`AllowanceCharge`](../wiki/Class.AllowanceCharge)[]

#### Set Signature

> **set** **charges**(`value`): `void`

Set the charges.

##### Parameters

###### value

[`AllowanceCharge`](../wiki/Class.AllowanceCharge)[]

##### Returns

`void`

#### Defined in

[entity/Document.ts:413](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L413)

***

### contractReference

#### Get Signature

> **get** **contractReference**(): [`Identifier`](../wiki/Class.Identifier)

Get the contract reference.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **contractReference**(`value`): `void`

Set the contract reference.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Defined in

[entity/Document.ts:231](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L231)

***

### currency

#### Get Signature

> **get** **currency**(): [`CurrencyCode`](../wiki/Class.CurrencyCode)

Get the currency.

##### Returns

[`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Set Signature

> **set** **currency**(`value`): `void`

Set the currency.

##### Parameters

###### value

[`CurrencyCode`](../wiki/Class.CurrencyCode)

##### Returns

`void`

#### Defined in

[entity/Document.ts:133](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L133)

***

### delivery

#### Get Signature

> **get** **delivery**(): [`Delivery`](../wiki/Class.Delivery)

Get the delivery.

##### Returns

[`Delivery`](../wiki/Class.Delivery)

#### Set Signature

> **set** **delivery**(`value`): `void`

Set the delivery.

##### Parameters

###### value

[`Delivery`](../wiki/Class.Delivery)

##### Returns

`void`

#### Defined in

[entity/Document.ts:315](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L315)

***

### documentType

#### Get Signature

> **get** **documentType**(): `DocumentTypes`

Get the document type.

##### Returns

`DocumentTypes`

#### Defined in

[entity/Document.ts:49](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L49)

***

### dueDate

#### Get Signature

> **get** **dueDate**(): [`DateOnly`](../wiki/Class.DateOnly)

Get the due date.

##### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Set Signature

> **set** **dueDate**(`value`): `void`

Set the due date.

##### Parameters

###### value

[`DateOnly`](../wiki/Class.DateOnly)

##### Returns

`void`

#### Defined in

[entity/Document.ts:91](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L91)

***

### id

#### Get Signature

> **get** **id**(): [`DocumentId`](../wiki/Class.DocumentId)

Get the document ID.

##### Returns

[`DocumentId`](../wiki/Class.DocumentId)

#### Set Signature

> **set** **id**(`value`): `void`

Set the document ID.

##### Parameters

###### value

[`DocumentId`](../wiki/Class.DocumentId)

##### Returns

`void`

#### Overrides

[`Entity`](../wiki/Class.Entity).[`id`](../wiki/Class.Entity#id-1)

#### Defined in

[entity/Document.ts:63](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L63)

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

[entity/Document.ts:77](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L77)

***

### lines

#### Get Signature

> **get** **lines**(): [`DocumentLine`](../wiki/Class.DocumentLine)[]

Get the document lines.

##### Returns

[`DocumentLine`](../wiki/Class.DocumentLine)[]

#### Set Signature

> **set** **lines**(`value`): `void`

Set the document lines.

##### Parameters

###### value

[`DocumentLine`](../wiki/Class.DocumentLine)[]

##### Returns

`void`

#### Defined in

[entity/Document.ts:385](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L385)

***

### notes

#### Get Signature

> **get** **notes**(): `string`

Get the notes.

##### Returns

`string`

#### Set Signature

> **set** **notes**(`value`): `void`

Set the notes.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/Document.ts:119](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L119)

***

### originatorDocumentReference

#### Get Signature

> **get** **originatorDocumentReference**(): [`Identifier`](../wiki/Class.Identifier)

Get the originator document reference.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **originatorDocumentReference**(`value`): `void`

Set the originator document reference.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Defined in

[entity/Document.ts:189](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L189)

***

### paidAmount

#### Get Signature

> **get** **paidAmount**(): `number`

Get the paid amount.

##### Returns

`number`

#### Set Signature

> **set** **paidAmount**(`value`): `void`

Set the paid amount.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/Document.ts:357](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L357)

***

### payee

#### Get Signature

> **get** **payee**(): [`Payee`](../wiki/Class.Payee)

Get the payee.

##### Returns

[`Payee`](../wiki/Class.Payee)

#### Set Signature

> **set** **payee**(`value`): `void`

Set the payee.

##### Parameters

###### value

[`Payee`](../wiki/Class.Payee)

##### Returns

`void`

#### Defined in

[entity/Document.ts:301](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L301)

***

### payment

#### Get Signature

> **get** **payment**(): [`Payment`](../wiki/Class.Payment)

Get the payment.

##### Returns

[`Payment`](../wiki/Class.Payment)

#### Set Signature

> **set** **payment**(`value`): `void`

Set the payment.

##### Parameters

###### value

[`Payment`](../wiki/Class.Payment)

##### Returns

`void`

#### Defined in

[entity/Document.ts:399](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L399)

***

### periodEnd

#### Get Signature

> **get** **periodEnd**(): [`DateOnly`](../wiki/Class.DateOnly)

Get the period end date.

##### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Set Signature

> **set** **periodEnd**(`value`): `void`

Set the period end date.

##### Parameters

###### value

[`DateOnly`](../wiki/Class.DateOnly)

##### Returns

`void`

#### Defined in

[entity/Document.ts:343](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L343)

***

### periodStart

#### Get Signature

> **get** **periodStart**(): [`DateOnly`](../wiki/Class.DateOnly)

Get the period start date.

##### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Set Signature

> **set** **periodStart**(`value`): `void`

Set the period start date.

##### Parameters

###### value

[`DateOnly`](../wiki/Class.DateOnly)

##### Returns

`void`

#### Defined in

[entity/Document.ts:329](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L329)

***

### precedingInvoiceReference

#### Get Signature

> **get** **precedingInvoiceReference**(): [`InvoiceReference`](../wiki/Class.InvoiceReference)[]

Get the preceding invoice reference.

##### Returns

[`InvoiceReference`](../wiki/Class.InvoiceReference)[]

#### Set Signature

> **set** **precedingInvoiceReference**(`value`): `void`

Set the preceding invoice reference.

##### Parameters

###### value

[`InvoiceReference`](../wiki/Class.InvoiceReference)[]

##### Returns

`void`

#### Defined in

[entity/Document.ts:245](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L245)

***

### purchaseOrderReference

#### Get Signature

> **get** **purchaseOrderReference**(): [`Identifier`](../wiki/Class.Identifier)

Get the purchase order reference.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **purchaseOrderReference**(`value`): `void`

Set the purchase order reference.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Defined in

[entity/Document.ts:175](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L175)

***

### roundingAmount

#### Get Signature

> **get** **roundingAmount**(): `number`

Get the rounding amount.

##### Returns

`number`

#### Set Signature

> **set** **roundingAmount**(`value`): `void`

Set the rounding amount.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/Document.ts:371](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L371)

***

### ruleset

#### Get Signature

> **get** **ruleset**(): [`AbstractRuleset`](../wiki/Class.AbstractRuleset)

Get the ruleset.

##### Returns

[`AbstractRuleset`](../wiki/Class.AbstractRuleset)

#### Defined in

[entity/Document.ts:56](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L56)

***

### salesOrderReference

#### Get Signature

> **get** **salesOrderReference**(): `string`

Get the sales order reference.

##### Returns

`string`

#### Set Signature

> **set** **salesOrderReference**(`value`): `void`

Set the sales order reference.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/Document.ts:203](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L203)

***

### seller

#### Get Signature

> **get** **seller**(): [`Party`](../wiki/Class.Party)

Get the seller.

##### Returns

[`Party`](../wiki/Class.Party)

#### Set Signature

> **set** **seller**(`value`): `void`

Set the seller.

##### Parameters

###### value

[`Party`](../wiki/Class.Party)

##### Returns

`void`

#### Defined in

[entity/Document.ts:273](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L273)

***

### taxAmount

#### Get Signature

> **get** **taxAmount**(): `number`

Get the tax amount.

##### Returns

`number`

#### Set Signature

> **set** **taxAmount**(`value`): `void`

Set the tax amount.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/Document.ts:455](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L455)

***

### taxCurrency

#### Get Signature

> **get** **taxCurrency**(): [`CurrencyCode`](../wiki/Class.CurrencyCode)

Get the tax currency.

##### Returns

[`CurrencyCode`](../wiki/Class.CurrencyCode)

#### Set Signature

> **set** **taxCurrency**(`value`): `void`

Set the tax currency.

##### Parameters

###### value

[`CurrencyCode`](../wiki/Class.CurrencyCode)

##### Returns

`void`

#### Defined in

[entity/Document.ts:469](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L469)

***

### taxes

#### Get Signature

> **get** **taxes**(): [`Tax`](../wiki/Class.Tax)[]

Get the taxes.

##### Returns

[`Tax`](../wiki/Class.Tax)[]

#### Set Signature

> **set** **taxes**(`value`): `void`

Set the taxes.

##### Parameters

###### value

[`Tax`](../wiki/Class.Tax)[]

##### Returns

`void`

#### Defined in

[entity/Document.ts:441](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L441)

***

### taxPointDate

#### Get Signature

> **get** **taxPointDate**(): [`DateOnly`](../wiki/Class.DateOnly)

Get the tax point date.

##### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Set Signature

> **set** **taxPointDate**(`value`): `void`

Set the tax point date.

##### Parameters

###### value

[`DateOnly`](../wiki/Class.DateOnly)

##### Returns

`void`

#### Defined in

[entity/Document.ts:427](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L427)

***

### tenderOrLotReference

#### Get Signature

> **get** **tenderOrLotReference**(): `string`

Get the tender or lot reference.

##### Returns

`string`

#### Set Signature

> **set** **tenderOrLotReference**(`value`): `void`

Set the tender or lot reference.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/Document.ts:217](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L217)

***

### type

#### Get Signature

> **get** **type**(): [`DocumentType`](../wiki/Class.DocumentType)

Get the document type.

##### Returns

[`DocumentType`](../wiki/Class.DocumentType)

#### Set Signature

> **set** **type**(`value`): `void`

Set the document type.

##### Parameters

###### value

[`DocumentType`](../wiki/Class.DocumentType)

##### Returns

`void`

#### Defined in

[entity/Document.ts:105](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L105)

***

### xmlNamespaces

#### Get Signature

> **get** **xmlNamespaces**(): `object`

Get the xml namespaces.

##### Returns

`object`

#### Set Signature

> **set** **xmlNamespaces**(`value`): `void`

Set the xml namespaces.

##### Parameters

###### value

##### Returns

`void`

#### Defined in

[entity/Document.ts:483](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L483)

## Methods

### equals()

> **equals**(`object`?): `boolean`

#### Parameters

##### object?

[`Entity`](../wiki/Class.Entity)\<[`IDocument`](../wiki/Interface.IDocument), `string`, [`DocumentId`](../wiki/Class.DocumentId)\>

#### Returns

`boolean`

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`equals`](../wiki/Class.Entity#equals)

#### Defined in

[base/Entity.ts:29](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L29)

***

### toJSON()

> **toJSON**(): [`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`IDocument`](../wiki/Interface.IDocument)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`toJSON`](../wiki/Class.Entity#tojson)

#### Defined in

[base/Entity.ts:53](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/base/Entity.ts#L53)

***

### toPrimitive()

> **toPrimitive**(): [`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`IDocument`](../wiki/Interface.IDocument)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`toPrimitive`](../wiki/Class.Entity#toprimitive)

#### Defined in

[entity/Document.ts:494](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L494)

***

### validate()

> **validate**(): `IValidationResult`

#### Returns

`IValidationResult`

#### Defined in

[entity/Document.ts:40](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L40)

***

### create()

> `static` **create**(`type`, `ruleset`, `props`): [`Document`](../wiki/Class.Document)

#### Parameters

##### type

`DocumentTypes`

##### ruleset

[`AbstractRuleset`](../wiki/Class.AbstractRuleset)

##### props

[`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`Document`](../wiki/Class.Document)

#### Defined in

[entity/Document.ts:29](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/entity/Document.ts#L29)
