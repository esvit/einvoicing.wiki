[einvoicing](../wiki/globals) / UblWriter

# Class: UblWriter

## Extends

- [`AbstractWriter`](../wiki/Class.AbstractWriter)

## Constructors

### new UblWriter()

> **new UblWriter**(): [`UblWriter`](../wiki/Class.UblWriter)

#### Returns

[`UblWriter`](../wiki/Class.UblWriter)

#### Inherited from

[`AbstractWriter`](../wiki/Class.AbstractWriter).[`constructor`](../wiki/Class.AbstractWriter#constructors)

## Methods

### write()

> **write**(`document`): `string`

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

#### Returns

`string`

#### Overrides

[`AbstractWriter`](../wiki/Class.AbstractWriter).[`write`](../wiki/Class.AbstractWriter#write)

#### Defined in

[writers/UblWriter.ts:14](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/writers/UblWriter.ts#L14)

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

#### Inherited from

[`AbstractWriter`](../wiki/Class.AbstractWriter).[`writeToFile`](../wiki/Class.AbstractWriter#writetofile)

#### Defined in

[writers/AbstractWriter.ts:15](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/writers/AbstractWriter.ts#L15)
