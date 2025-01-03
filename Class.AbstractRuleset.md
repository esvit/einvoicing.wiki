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

[ruleset/AbstractRuleset.ts:25](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/ruleset/AbstractRuleset.ts#L25)

## Methods

### getCustomizationID()

> `abstract` **getCustomizationID**(): `string`

#### Returns

`string`

#### Defined in

[ruleset/AbstractRuleset.ts:23](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/ruleset/AbstractRuleset.ts#L23)

***

### validate()

> **validate**(`document`): `IValidationResult`

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

#### Returns

`IValidationResult`

#### Defined in

[ruleset/AbstractRuleset.ts:27](https://github.com/esvit/einvoicing/blob/f615fc25435bf9ea1f9c4da7763f8572014a3b03/src/ruleset/AbstractRuleset.ts#L27)
