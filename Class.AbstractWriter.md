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

[writers/AbstractWriter.ts:13](https://github.com/esvit/einvoicing/blob/a377dd90c7b5340cf44c8d9032f921bb53991991/src/writers/AbstractWriter.ts#L13)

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

[writers/AbstractWriter.ts:15](https://github.com/esvit/einvoicing/blob/a377dd90c7b5340cf44c8d9032f921bb53991991/src/writers/AbstractWriter.ts#L15)
