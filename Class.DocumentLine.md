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

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L18)

## Properties

### \_id

> `protected` `readonly` **\_id**: [`DocumentLineId`](../wiki/Class.DocumentLineId)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`_id`](../wiki/Class.Entity#_id)

#### Defined in

[base/Entity.ts:15](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L15)

***

### props

> `protected` **props**: [`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`props`](../wiki/Class.Entity#props-1)

#### Defined in

[base/Entity.ts:16](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L16)

## Accessors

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

[`Entity`](../wiki/Class.Entity)\<[`IDocumentLine`](../wiki/Interface.IDocumentLine), `string`, [`DocumentLineId`](../wiki/Class.DocumentLineId)\>

#### Returns

`boolean`

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`equals`](../wiki/Class.Entity#equals)

#### Defined in

[base/Entity.ts:27](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L27)

***

### toJSON()

> **toJSON**(): [`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Returns

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Inherited from

[`Entity`](../wiki/Class.Entity).[`toJSON`](../wiki/Class.Entity#tojson)

#### Defined in

[base/Entity.ts:51](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/base/Entity.ts#L51)

***

### toPrimitive()

> **toPrimitive**(): [`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Returns

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Overrides

[`Entity`](../wiki/Class.Entity).[`toPrimitive`](../wiki/Class.Entity#toprimitive)

#### Defined in

[entity/DocumentLine.ts:17](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/entity/DocumentLine.ts#L17)

***

### create()

> `static` **create**(`props`): [`DocumentLine`](../wiki/Class.DocumentLine)

#### Parameters

##### props

[`IDocumentLine`](../wiki/Interface.IDocumentLine)

#### Returns

[`DocumentLine`](../wiki/Class.DocumentLine)

#### Defined in

[entity/DocumentLine.ts:13](https://github.com/esvit/einvoicing/blob/d4bae26e317035ae62a1c08d330d3d2a2a82012d/src/entity/DocumentLine.ts#L13)
