[einvoicing](../wiki/globals) / AbstractRuleset

# Class: `abstract` AbstractRuleset

## Extended by

- [`PeppolRuleset`](../wiki/Class.PeppolRuleset)

## Constructors

### new AbstractRuleset()

> **new AbstractRuleset**(): [`AbstractRuleset`](../wiki/Class.AbstractRuleset)

#### Returns

[`AbstractRuleset`](../wiki/Class.AbstractRuleset)

## Accessors

### rules

#### Get Signature

> **get** `abstract` **rules**(): `object`

##### Returns

`object`

#### Defined in

[ruleset/AbstractRuleset.ts:24](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/ruleset/AbstractRuleset.ts#L24)

## Methods

### getCustomizationID()

> `abstract` **getCustomizationID**(): `string`

#### Returns

`string`

#### Defined in

[ruleset/AbstractRuleset.ts:22](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/ruleset/AbstractRuleset.ts#L22)

***

### validate()

> **validate**(`document`): `IValidationResult`

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

#### Returns

`IValidationResult`

#### Defined in

[ruleset/AbstractRuleset.ts:26](https://github.com/esvit/einvoicing/blob/fa6aa5acd1ffc6c1bc48485e2b0efb098bf67823/src/ruleset/AbstractRuleset.ts#L26)
