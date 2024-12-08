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

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L18)

## Properties

### \_id

> `protected` `readonly` **\_id**: [`DocumentId`](../wiki/Class.DocumentId)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`_id`](../wiki/Class.Entity#_id)

#### Defined in

[base/Entity.ts:15](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L15)

***

### props

> `protected` **props**: [`IDocument`](../wiki/Interface.IDocument)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`props`](../wiki/Class.Entity#props-1)

#### Defined in

[base/Entity.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L16)

## Accessors

### attachments

#### Get Signature

> **get** **attachments**(): [`Attachment`](../wiki/Class.Attachment)[]

##### Returns

[`Attachment`](../wiki/Class.Attachment)[]

#### Defined in

[entity/Document.ts:17](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/entity/Document.ts#L17)

***

### dueDate

#### Get Signature

> **get** **dueDate**(): [`DateOnly`](../wiki/Class.DateOnly)

##### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[entity/Document.ts:21](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/entity/Document.ts#L21)

***

### id

#### Get Signature

> **get** **id**(): `H`

##### Returns

`H`

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`id`](../wiki/Class.Entity#id-1)

#### Defined in

[base/Entity.ts:43](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L43)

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

[base/Entity.ts:27](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L27)

***

### toJSON()

> **toJSON**(): [`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`IDocument`](../wiki/Interface.IDocument)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`toJSON`](../wiki/Class.Entity#tojson)

#### Defined in

[base/Entity.ts:51](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L51)

***

### toPrimitive()

> **toPrimitive**(): [`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`IDocument`](../wiki/Interface.IDocument)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`toPrimitive`](../wiki/Class.Entity#toprimitive)

#### Defined in

[entity/Document.ts:25](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/entity/Document.ts#L25)

***

### create()

> `static` **create**(`props`): [`Document`](../wiki/Class.Document)

#### Parameters

##### props

[`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`Document`](../wiki/Class.Document)

#### Defined in

[entity/Document.ts:13](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/entity/Document.ts#L13)
