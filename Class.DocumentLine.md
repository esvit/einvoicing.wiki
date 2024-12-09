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

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/Entity.ts#L18)

## Properties

### \_id

> `protected` `readonly` **\_id**: [`DocumentLineId`](../wiki/Class.DocumentLineId)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`_id`](../wiki/Class.Entity#_id)

#### Defined in

[base/Entity.ts:15](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/Entity.ts#L15)

***

### props

> `protected` **props**: [`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`props`](../wiki/Class.Entity#props-1)

#### Defined in

[base/Entity.ts:16](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/Entity.ts#L16)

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

[entity/DocumentLine.ts:277](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L277)

***

### baseQuantity

#### Get Signature

> **get** **baseQuantity**(): `number`

Get the base quantity.

##### Returns

`number`

#### Set Signature

> **set** **baseQuantity**(`value`): `void`

Set the base quantity.

##### Parameters

###### value

`number`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:263](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L263)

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

[entity/DocumentLine.ts:67](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L67)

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

[entity/DocumentLine.ts:165](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L165)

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

[entity/DocumentLine.ts:291](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L291)

***

### classificationIdentifiers

#### Get Signature

> **get** **classificationIdentifiers**(): [`Identifier`](../wiki/Class.Identifier)[]

Get the classification identifiers.

##### Returns

[`Identifier`](../wiki/Class.Identifier)[]

#### Set Signature

> **set** **classificationIdentifiers**(`value`): `void`

Set the classification identifiers.

##### Parameters

###### value

[`Identifier`](../wiki/Class.Identifier)[]

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:221](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L221)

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

[entity/DocumentLine.ts:137](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L137)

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

[entity/DocumentLine.ts:25](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L25)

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

[entity/DocumentLine.ts:123](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L123)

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

[entity/DocumentLine.ts:249](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L249)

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

[entity/DocumentLine.ts:39](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L39)

***

### orderLineReference

#### Get Signature

> **get** **orderLineReference**(): `string`

Get the order line reference.

##### Returns

`string`

#### Set Signature

> **set** **orderLineReference**(`value`): `void`

Set the order line reference.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:81](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L81)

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

[entity/DocumentLine.ts:207](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L207)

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

[entity/DocumentLine.ts:109](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L109)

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

[entity/DocumentLine.ts:95](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L95)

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

[entity/DocumentLine.ts:235](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L235)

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

[entity/DocumentLine.ts:151](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L151)

***

### sellerIdentifier

#### Get Signature

> **get** **sellerIdentifier**(): `string`

Get the seller identifier.

##### Returns

`string`

#### Set Signature

> **set** **sellerIdentifier**(`value`): `void`

Set the seller identifier.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:179](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L179)

***

### standardIdentifier

#### Get Signature

> **get** **standardIdentifier**(): `string`

Get the standard identifier.

##### Returns

`string`

#### Set Signature

> **set** **standardIdentifier**(`value`): `void`

Set the standard identifier.

##### Parameters

###### value

`string`

##### Returns

`void`

#### Defined in

[entity/DocumentLine.ts:193](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L193)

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

[entity/DocumentLine.ts:305](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L305)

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

[entity/DocumentLine.ts:53](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L53)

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

[base/Entity.ts:27](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/Entity.ts#L27)

***

### toJSON()

> **toJSON**(): [`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Returns

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`toJSON`](../wiki/Class.Entity#tojson)

#### Defined in

[base/Entity.ts:51](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/Entity.ts#L51)

***

### toPrimitive()

> **toPrimitive**(): [`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Returns

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`toPrimitive`](../wiki/Class.Entity#toprimitive)

#### Defined in

[entity/DocumentLine.ts:316](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L316)

***

### create()

> `static` **create**(`props`): [`DocumentLine`](../wiki/Class.DocumentLine)

#### Parameters

##### props

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Returns

[`DocumentLine`](../wiki/Class.DocumentLine)

#### Defined in

[entity/DocumentLine.ts:18](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/entity/DocumentLine.ts#L18)
