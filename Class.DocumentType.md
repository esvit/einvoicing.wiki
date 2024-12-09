[einvoicing](../wiki/globals) / DocumentType

# Class: DocumentType

## Extends

- [`ValueObject`](../wiki/Class.ValueObject)\<\{ `type`: `string`; \}\>

## Constructors

### new DocumentType()

> `protected` **new DocumentType**(`props`): [`DocumentType`](../wiki/Class.DocumentType)

#### Parameters

##### props

###### type

`string`

#### Returns

[`DocumentType`](../wiki/Class.DocumentType)

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`constructor`](../wiki/Class.ValueObject#constructors)

#### Defined in

[base/ValueObject.ts:18](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/ValueObject.ts#L18)

## Properties

### props

> `readonly` **props**: `object`

#### type

> **type**: `string`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`props`](../wiki/Class.ValueObject#props-1)

#### Defined in

[base/ValueObject.ts:16](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/ValueObject.ts#L16)

## Methods

### equals()

> **equals**(`vo`?): `boolean`

#### Parameters

##### vo?

[`ValueObject`](../wiki/Class.ValueObject)\<\{ `type`: `string`; \}\>

#### Returns

`boolean`

#### Inherited from

[`ValueObject`](../wiki/Class.ValueObject).[`equals`](../wiki/Class.ValueObject#equals)

#### Defined in

[base/ValueObject.ts:22](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/base/ValueObject.ts#L22)

***

### toPrimitive()

> **toPrimitive**(): `string`

#### Returns

`string`

#### Defined in

[valueObject/DocumentType.ts:17](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/valueObject/DocumentType.ts#L17)

***

### create()

> `static` **create**(`type`): [`DocumentType`](../wiki/Class.DocumentType)

#### Parameters

##### type

`string`

#### Returns

[`DocumentType`](../wiki/Class.DocumentType)

#### Defined in

[valueObject/DocumentType.ts:13](https://github.com/esvit/einvoicing/blob/324597ecef091c74dffffb6fe4368ac043b92953/src/valueObject/DocumentType.ts#L13)
