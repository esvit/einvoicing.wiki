[einvoicing](../wiki/globals) / Entity

# Class: `abstract` Entity\<T, E, H\>

## Extended by

- [`Document`](../wiki/Class.Document)
- [`DocumentLine`](../wiki/Class.DocumentLine)
- [`Tax`](../wiki/Class.Tax)

## Type Parameters

• **T**

• **E**

• **H** *extends* [`EntityId`](../wiki/Class.EntityId)\<`E`\>

## Constructors

### new Entity()

> `protected` **new Entity**\<`T`, `E`, `H`\>(`props`, `id`?): [`Entity`](../wiki/Class.Entity)\<`T`, `E`, `H`\>

#### Parameters

##### props

`T`

##### id?

`E` | `H`

#### Returns

[`Entity`](../wiki/Class.Entity)\<`T`, `E`, `H`\>

#### Defined in

[base/Entity.ts:18](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L18)

## Properties

### \_id

> `protected` `readonly` **\_id**: `H`

#### Defined in

[base/Entity.ts:15](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L15)

***

### props

> `protected` **props**: `T`

#### Defined in

[base/Entity.ts:16](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L16)

## Accessors

### id

#### Get Signature

> **get** **id**(): `H`

##### Returns

`H`

#### Defined in

[base/Entity.ts:43](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L43)

## Methods

### equals()

> **equals**(`object`?): `boolean`

#### Parameters

##### object?

[`Entity`](../wiki/Class.Entity)\<`T`, `E`, `H`\>

#### Returns

`boolean`

#### Defined in

[base/Entity.ts:27](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L27)

***

### toJSON()

> **toJSON**(): `T`

#### Returns

`T`

#### Defined in

[base/Entity.ts:51](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L51)

***

### toPrimitive()

> **toPrimitive**(): `T`

#### Returns

`T`

#### Defined in

[base/Entity.ts:47](https://github.com/esvit/einvoicing/blob/a07a6d9c6740442eaf92a9d23b7cce27cc1d8b3b/src/base/Entity.ts#L47)
