[einvoicing](../wiki/globals) / UblReader

# Class: UblReader

## Link

https://docs.peppol.eu/poacc/billing/3.0/2024-Q2/syntax/ubl-invoice/tree/

## Extends

- [`AbstractReader`](../wiki/Class.AbstractReader)

## Constructors

### new UblReader()

> **new UblReader**(): [`UblReader`](../wiki/Class.UblReader)

#### Returns

[`UblReader`](../wiki/Class.UblReader)

#### Inherited from

[`AbstractReader`](../wiki/Class.AbstractReader).[`constructor`](../wiki/Class.AbstractReader#constructors)

## Methods

### addressFromXmlNode()

> **addressFromXmlNode**(`node`): [`Address`](../wiki/Class.Address)

#### Parameters

##### node

`any`

#### Returns

[`Address`](../wiki/Class.Address)

#### Defined in

[readers/UblReader.ts:457](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L457)

***

### allowanceOrChargeFromXmlNode()

> **allowanceOrChargeFromXmlNode**(`node`, `taxes`): [`AllowanceCharge`](../wiki/Class.AllowanceCharge)

#### Parameters

##### node

`any`

##### taxes

[`Tax`](../wiki/Class.Tax)[]

#### Returns

[`AllowanceCharge`](../wiki/Class.AllowanceCharge)

#### Defined in

[readers/UblReader.ts:489](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L489)

***

### contactFromXmlNode()

> **contactFromXmlNode**(`node`): `Contact`

#### Parameters

##### node

`any`

#### Returns

`Contact`

#### Defined in

[readers/UblReader.ts:477](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L477)

***

### deliveryFromXmlNode()

> **deliveryFromXmlNode**(`node`): [`Delivery`](../wiki/Class.Delivery)

#### Parameters

##### node

`any`

#### Returns

[`Delivery`](../wiki/Class.Delivery)

#### Defined in

[readers/UblReader.ts:372](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L372)

***

### documentLineFromXmlNode()

> **documentLineFromXmlNode**(`node`, `documentType`, `taxes`): [`DocumentLine`](../wiki/Class.DocumentLine)

#### Parameters

##### node

`any`

##### documentType

`DocumentTypes`

##### taxes

[`Tax`](../wiki/Class.Tax)[]

#### Returns

[`DocumentLine`](../wiki/Class.DocumentLine)

#### Defined in

[readers/UblReader.ts:527](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L527)

***

### partyFromXmlNode()

> **partyFromXmlNode**(`node`): [`Party`](../wiki/Class.Party)

#### Parameters

##### node

`any`

#### Returns

[`Party`](../wiki/Class.Party)

#### Defined in

[readers/UblReader.ts:310](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L310)

***

### payeeFromXmlNode()

> **payeeFromXmlNode**(`node`): [`Payee`](../wiki/Class.Payee)

#### Parameters

##### node

`any`

#### Returns

[`Payee`](../wiki/Class.Payee)

#### Defined in

[readers/UblReader.ts:353](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L353)

***

### paymentFromXmlNode()

> **paymentFromXmlNode**(`node`): [`Payment`](../wiki/Class.Payment)

#### Parameters

##### node

`any`

#### Returns

[`Payment`](../wiki/Class.Payment)

#### Defined in

[readers/UblReader.ts:392](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L392)

***

### periodFromXmlNode()

> **periodFromXmlNode**(`node`): `object`

#### Parameters

##### node

`any`

#### Returns

`object`

##### periodEnd

> **periodEnd**: [`DateOnly`](../wiki/Class.DateOnly)

##### periodStart

> **periodStart**: [`DateOnly`](../wiki/Class.DateOnly)

#### Defined in

[readers/UblReader.ts:517](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L517)

***

### read()

> **read**(`content`): `Promise`\<[`Document`](../wiki/Class.Document)\>

#### Parameters

##### content

`string`

#### Returns

`Promise`\<[`Document`](../wiki/Class.Document)\>

#### Overrides

[`AbstractReader`](../wiki/Class.AbstractReader).[`read`](../wiki/Class.AbstractReader#read)

#### Defined in

[readers/UblReader.ts:49](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/UblReader.ts#L49)

***

### readFromFile()

> **readFromFile**(`filename`): `Promise`\<[`Document`](../wiki/Class.Document)\>

#### Parameters

##### filename

`string`

#### Returns

`Promise`\<[`Document`](../wiki/Class.Document)\>

#### Inherited from

[`AbstractReader`](../wiki/Class.AbstractReader).[`readFromFile`](../wiki/Class.AbstractReader#readfromfile)

#### Defined in

[readers/AbstractReader.ts:14](https://github.com/esvit/einvoicing/blob/90d5aa1f1a6902219690a2c4c9f98fa7acdcde22/src/readers/AbstractReader.ts#L14)
