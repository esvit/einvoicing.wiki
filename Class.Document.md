[einvoicing](../wiki/globals) / Document

# Class: Document

## Extends

- [`Entity`](../wiki/Class.Entity)\<[`IDocument`](../wiki/Interface.IDocument), `string`, [`DocumentId`](../wiki/Class.DocumentId)\>

## Constructors

### new Document()

> **new Document**(`props`, `id`?): [`Document`](../wiki/Class.Document)

#### Parameters

##### props

[`IDocument`](../wiki/Interface.IDocument)

##### id?

[`DocumentId`](../wiki/Class.DocumentId)

#### Returns

[`Document`](../wiki/Class.Document)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`constructor`](../wiki/Class.Entity#constructors)

#### Defined in

[entity/Document.ts:35](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L35)

## Properties

### \_documentType

> `protected` **\_documentType**: `DocumentTypes`

#### Defined in

[entity/Document.ts:33](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L33)

***

### \_id

> `protected` `readonly` **\_id**: [`DocumentId`](../wiki/Class.DocumentId)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`_id`](../wiki/Class.Entity#_id)

#### Defined in

[base/Entity.ts:17](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L17)

***

### \_ruleset

> `protected` **\_ruleset**: [`AbstractRuleset`](../wiki/Class.AbstractRuleset)

#### Defined in

[entity/Document.ts:32](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L32)

***

### props

> `protected` **props**: [`IDocument`](../wiki/Interface.IDocument)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`props`](../wiki/Class.Entity#props-1)

#### Defined in

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L18)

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

[entity/Document.ts:304](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L304)

***

### businessProcess

#### Get Signature

> **get** **businessProcess**(): `string`

Get the business process.

##### Returns

`string`

#### Set Signature

> **set** **businessProcess**(`value`): `void`

Set the business process.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/Document.ts:108](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L108)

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

[entity/Document.ts:332](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L332)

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

[entity/Document.ts:206](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L206)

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

[entity/Document.ts:192](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L192)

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

[entity/Document.ts:458](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L458)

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

[entity/Document.ts:276](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L276)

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

[entity/Document.ts:178](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L178)

***

### customizationId

#### Get Signature

> **get** **customizationId**(): `string`

Get the customization ID.

##### Returns

`string`

#### Set Signature

> **set** **customizationId**(`value`): `void`

Set the customization ID.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/Document.ts:94](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L94)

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

[entity/Document.ts:360](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L360)

***

### documentType

#### Get Signature

> **get** **documentType**(): `DocumentTypes`

Get the document type.

##### Returns

`DocumentTypes`

#### Defined in

[entity/Document.ts:66](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L66)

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

[entity/Document.ts:136](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L136)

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

[entity/Document.ts:80](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L80)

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

[entity/Document.ts:122](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L122)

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

[entity/Document.ts:430](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L430)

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

[entity/Document.ts:164](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L164)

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

[entity/Document.ts:234](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L234)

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

[entity/Document.ts:402](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L402)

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

[entity/Document.ts:346](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L346)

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

[entity/Document.ts:444](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L444)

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

[entity/Document.ts:388](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L388)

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

[entity/Document.ts:374](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L374)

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

[entity/Document.ts:290](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L290)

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

[entity/Document.ts:220](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L220)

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

[entity/Document.ts:416](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L416)

***

### ruleset

#### Get Signature

> **get** **ruleset**(): [`AbstractRuleset`](../wiki/Class.AbstractRuleset)

Get the ruleset.

##### Returns

[`AbstractRuleset`](../wiki/Class.AbstractRuleset)

#### Defined in

[entity/Document.ts:73](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L73)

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

[entity/Document.ts:248](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L248)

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

[entity/Document.ts:318](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L318)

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

[entity/Document.ts:500](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L500)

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

[entity/Document.ts:514](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L514)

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

[entity/Document.ts:486](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L486)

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

[entity/Document.ts:472](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L472)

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

[entity/Document.ts:262](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L262)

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

[entity/Document.ts:150](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L150)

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

[entity/Document.ts:528](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L528)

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

[base/Entity.ts:29](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L29)

***

### toJSON()

> **toJSON**(): [`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`IDocument`](../wiki/Interface.IDocument)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`toJSON`](../wiki/Class.Entity#tojson)

#### Defined in

[base/Entity.ts:53](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L53)

***

### toPrimitive()

> **toPrimitive**(): [`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`IDocument`](../wiki/Interface.IDocument)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`toPrimitive`](../wiki/Class.Entity#toprimitive)

#### Defined in

[entity/Document.ts:539](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L539)

***

### validate()

> **validate**(): `IValidationResult`

#### Returns

`IValidationResult`

#### Defined in

[entity/Document.ts:57](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L57)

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

[entity/Document.ts:46](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/Document.ts#L46)
