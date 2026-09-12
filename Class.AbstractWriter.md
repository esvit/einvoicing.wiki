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

[writers/AbstractWriter.ts:12](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/writers/AbstractWriter.ts#L12)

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

[writers/AbstractWriter.ts:14](https://github.com/esvit/einvoicing/blob/82a46b37e26a09ad19c4caa66e0dcb6b2e487739/src/writers/AbstractWriter.ts#L14)
