[einvoicing](../wiki/globals) / DocumentLine

# Class: DocumentLine

## Extends

- [`Entity`](../wiki/Class.Entity)\<[`IDocumentLine`](../wiki/Interface.IDocumentLine), `string`, [`DocumentLineId`](../wiki/Class.DocumentLineId)\>

## Constructors

### new DocumentLine()

> `protected` **new DocumentLine**(`props`, `id`?): [`DocumentLine`](../wiki/Class.DocumentLine)

#### Parameters

##### props

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

##### id?

`string` | [`DocumentLineId`](../wiki/Class.DocumentLineId)

#### Returns

[`DocumentLine`](../wiki/Class.DocumentLine)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`constructor`](../wiki/Class.Entity#constructors)

#### Defined in

[base/Entity.ts:20](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L20)

## Properties

### \_id

> `protected` `readonly` **\_id**: [`DocumentLineId`](../wiki/Class.DocumentLineId)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`_id`](../wiki/Class.Entity#_id)

#### Defined in

[base/Entity.ts:17](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L17)

***

### props

> `protected` **props**: [`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`props`](../wiki/Class.Entity#props-1)

#### Defined in

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L18)

## Accessors

### attributes

#### Get Signature

> **get** **attributes**(): [`Attribute`](../wiki/Class.Attribute)[]

Get the attributes.

##### Returns

[`Attribute`](../wiki/Class.Attribute)[]

#### Set Signature

> **set** **attributes**(`value`): `void`

Set the attributes.

##### Parameters

###### value

[`Attribute`](../wiki/Class.Attribute)[]

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:284](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L284)

***

### baseQuantity

#### Get Signature

> **get** **baseQuantity**(): `Quantity`

Get the base quantity.

##### Returns

`Quantity`

#### Set Signature

> **set** **baseQuantity**(`value`): `void`

Set the base quantity.

##### Parameters

###### value

`Quantity`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:270](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L270)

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

[entity/DocumentLine.ts:72](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L72)

***

### buyerIdentifier

#### Get Signature

> **get** **buyerIdentifier**(): `string`

Get the buyer identifier.

##### Returns

`string`

#### Set Signature

> **set** **buyerIdentifier**(`value`): `void`

Set the buyer identifier.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:170](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L170)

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

[entity/DocumentLine.ts:298](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L298)

***

### classificationIdentifiers

#### Get Signature

> **get** **classificationIdentifiers**(): [`Identifier`](../wiki/Class.Identifier)[] \| `ListIdentifier`[]

Get the classification identifiers.

##### Returns

[`Identifier`](../wiki/Class.Identifier)[] \| `ListIdentifier`[]

#### Set Signature

> **set** **classificationIdentifiers**(`value`): `void`

Set the classification identifiers.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)[] | `ListIdentifier`[]

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:226](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L226)

***

### description

#### Get Signature

> **get** **description**(): `string`

Get the description.

##### Returns

`string`

#### Set Signature

> **set** **description**(`value`): `void`

Set the description.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:142](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L142)

***

### id

#### Get Signature

> **get** **id**(): [`DocumentLineId`](../wiki/Class.DocumentLineId)

Get the document line ID.

##### Returns

[`DocumentLineId`](../wiki/Class.DocumentLineId)

#### Set Signature

> **set** **id**(`value`): `void`

Set the document line ID.

##### Parameters

###### value

[`DocumentLineId`](../wiki/Class.DocumentLineId)

##### Returns

`void`

#### Overrides

[`Entity`](../wiki/Class.Entity).[`id`](../wiki/Class.Entity#id-1)

#### Defined in

[entity/DocumentLine.ts:30](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L30)

***

### name

#### Get Signature

> **get** **name**(): `string`

Get the name.

##### Returns

`string`

#### Set Signature

> **set** **name**(`value`): `void`

Set the name.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:128](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L128)

***

### netAmount

#### Get Signature

> **get** **netAmount**(): `number`

Get the net amount

##### Returns

`number`

#### Set Signature

> **set** **netAmount**(`value`): `void`

Set the net amount

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:256](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L256)

***

### note

#### Get Signature

> **get** **note**(): `string`

Get the note.

##### Returns

`string`

#### Set Signature

> **set** **note**(`value`): `void`

Set the note.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:44](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L44)

***

### orderLineReference

#### Get Signature

> **get** **orderLineReference**(): [`Identifier`](../wiki/Class.Identifier)

Get the order line reference.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **orderLineReference**(`value`): `void`

Set the order line reference.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:86](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L86)

***

### originCountryCode

#### Get Signature

> **get** **originCountryCode**(): `string`

Get the origin country code.

##### Returns

`string`

#### Set Signature

> **set** **originCountryCode**(`value`): `void`

Set the origin country code.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:212](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L212)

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

[entity/DocumentLine.ts:114](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L114)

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

[entity/DocumentLine.ts:100](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L100)

***

### price

#### Get Signature

> **get** **price**(): `number`

Get the price.

##### Returns

`number`

#### Set Signature

> **set** **price**(`value`): `void`

Set the price.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:242](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L242)

***

### quantity

#### Get Signature

> **get** **quantity**(): `number`

Get the quantity.

##### Returns

`number`

#### Set Signature

> **set** **quantity**(`value`): `void`

Set the quantity.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:156](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L156)

***

### sellerIdentifier

#### Get Signature

> **get** **sellerIdentifier**(): [`Identifier`](../wiki/Class.Identifier)

Get the seller identifier.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **sellerIdentifier**(`value`): `void`

Set the seller identifier.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:184](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L184)

***

### standardIdentifier

#### Get Signature

> **get** **standardIdentifier**(): [`Identifier`](../wiki/Class.Identifier)

Get the standard identifier.

##### Returns

[`Identifier`](../wiki/Class.Identifier)

#### Set Signature

> **set** **standardIdentifier**(`value`): `void`

Set the standard identifier.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:198](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L198)

***

### tax

#### Get Signature

> **get** **tax**(): [`Tax`](../wiki/Class.Tax)

Get the tax.

##### Returns

[`Tax`](../wiki/Class.Tax)

#### Set Signature

> **set** **tax**(`value`): `void`

Set the tax.

##### Parameters

###### value

[`Tax`](../wiki/Class.Tax)

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:312](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L312)

***

### unitCode

#### Get Signature

> **get** **unitCode**(): `string`

Get the unit code.

##### Returns

`string`

#### Set Signature

> **set** **unitCode**(`value`): `void`

Set the unit code.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:58](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L58)

## Methods

### equals()

> **equals**(`object`?): `boolean`

#### Parameters

##### object?

[`Entity`](../wiki/Class.Entity)\<[`IDocumentLine`](../wiki/Interface.IDocumentLine), `string`, [`DocumentLineId`](../wiki/Class.DocumentLineId)\>

#### Returns

`boolean`

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`equals`](../wiki/Class.Entity#equals)

#### Defined in

[base/Entity.ts:29](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L29)

***

### toJSON()

> **toJSON**(): [`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Returns

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`toJSON`](../wiki/Class.Entity#tojson)

#### Defined in

[base/Entity.ts:53](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/base/Entity.ts#L53)

***

### toPrimitive()

> **toPrimitive**(): [`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Returns

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`toPrimitive`](../wiki/Class.Entity#toprimitive)

#### Defined in

[entity/DocumentLine.ts:323](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L323)

***

### create()

> `static` **create**(`props`): [`DocumentLine`](../wiki/Class.DocumentLine)

#### Parameters

##### props

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Returns

[`DocumentLine`](../wiki/Class.DocumentLine)

#### Defined in

[entity/DocumentLine.ts:23](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/entity/DocumentLine.ts#L23)
