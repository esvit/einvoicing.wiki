[einvoicing](../wiki/globals) / Document

# Class: Document

## Extends

- `Entity`\<[`IDocument`](../wiki/Interface.IDocument), `string`, [`DocumentId`](../wiki/Class.DocumentId)\>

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

`Entity<IDocument, string, DocumentId>.constructor`

#### Defined in

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L18)

## Properties

### \_id

> `protected` `readonly` **\_id**: [`DocumentId`](../wiki/Class.DocumentId)

#### Inherited from

`Entity._id`

#### Defined in

[base/Entity.ts:15](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L15)

***

### props

> `protected` **props**: [`IDocument`](../wiki/Interface.IDocument)

#### Inherited from

`Entity.props`

#### Defined in

[base/Entity.ts:16](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L16)

## Accessors

### attachments

#### Get Signature

> **get** **attachments**(): [`Attachment`](../wiki/Class.Attachment)[]

##### Returns

[`Attachment`](../wiki/Class.Attachment)[]

#### Defined in

[entity/Document.ts:17](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/entity/Document.ts#L17)

***

### dueDate

#### Get Signature

> **get** **dueDate**(): [`DateOnly`](../wiki/Class.DateOnly)

##### Returns

[`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[entity/Document.ts:21](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/entity/Document.ts#L21)

***

### id

#### Get Signature

> **get** **id**(): `H`

##### Returns

`H`

#### Inherited from

`Entity.id`

#### Defined in

[base/Entity.ts:43](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L43)

## Methods

### equals()

> **equals**(`object`?): `boolean`

#### Parameters

##### object?

`Entity`\<[`IDocument`](../wiki/Interface.IDocument), `string`, [`DocumentId`](../wiki/Class.DocumentId)\>

#### Returns

`boolean`

#### Inherited from

`Entity.equals`

#### Defined in

[base/Entity.ts:27](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L27)

***

### toJSON()

> **toJSON**(): [`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`IDocument`](../wiki/Interface.IDocument)

#### Inherited from

`Entity.toJSON`

#### Defined in

[base/Entity.ts:51](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/base/Entity.ts#L51)

***

### toPrimitive()

> **toPrimitive**(): [`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`IDocument`](../wiki/Interface.IDocument)

#### Overrides

`Entity.toPrimitive`

#### Defined in

[entity/Document.ts:25](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/entity/Document.ts#L25)

***

### create()

> `static` **create**(`props`): [`Document`](../wiki/Class.Document)

#### Parameters

##### props

[`IDocument`](../wiki/Interface.IDocument)

#### Returns

[`Document`](../wiki/Class.Document)

#### Defined in

[entity/Document.ts:13](https://github.com/esvit/einvoicing/blob/1c90a19f6974459b73a590c4b7f084f8bc8e4b5b/src/entity/Document.ts#L13)
