[einvoicing](../wiki/globals) / AbstractWriter

# Class: `abstract` AbstractWriter

## Extended by

- [`UblWriter`](../wiki/Class.UblWriter)

## Constructors

### new AbstractWriter()

> **new AbstractWriter**(): [`AbstractWriter`](../wiki/Class.AbstractWriter)

#### Returns

[`AbstractWriter`](../wiki/Class.AbstractWriter)

## Methods

### write()

> `abstract` **write**(`document`): `string`

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

#### Returns

`string`

#### Defined in

[writers/AbstractWriter.ts:12](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/writers/AbstractWriter.ts#L12)

***

### writeToFile()

> **writeToFile**(`document`, `filename`): `Promise`\<`void`\>

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

##### filename

`string`

#### Returns

`Promise`\<`void`\>

#### Defined in

[writers/AbstractWriter.ts:14](https://github.com/esvit/einvoicing/blob/182739ddca165a7758b82ec054d1f94ef62615cd/src/writers/AbstractWriter.ts#L14)
