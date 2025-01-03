[einvoicing](../wiki/globals) / PeppolRuleset

# Class: PeppolRuleset

## Extends

- [`AbstractRuleset`](../wiki/Class.AbstractRuleset)

## Constructors

### new PeppolRuleset()

> **new PeppolRuleset**(): [`PeppolRuleset`](../wiki/Class.PeppolRuleset)

#### Returns

[`PeppolRuleset`](../wiki/Class.PeppolRuleset)

#### Inherited from

[`AbstractRuleset`](../wiki/Class.AbstractRuleset).[`constructor`](../wiki/Class.AbstractRuleset#constructors)

## Accessors

### rules

#### Get Signature

> **get** **rules**(): `object`

##### Returns

`object`

#### Overrides

[`AbstractRuleset`](../wiki/Class.AbstractRuleset).[`rules`](../wiki/Class.AbstractRuleset#rules)

#### Defined in

[ruleset/PeppolRuleset.ts:17](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/ruleset/PeppolRuleset.ts#L17)

## Methods

### getCustomizationID()

> **getCustomizationID**(): `string`

#### Returns

`string`

#### Overrides

[`AbstractRuleset`](../wiki/Class.AbstractRuleset).[`getCustomizationID`](../wiki/Class.AbstractRuleset#getcustomizationid)

#### Defined in

[ruleset/PeppolRuleset.ts:13](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/ruleset/PeppolRuleset.ts#L13)

***

### validate()

> **validate**(`document`): `IValidationResult`

#### Parameters

##### document

[`Document`](../wiki/Class.Document)

#### Returns

`IValidationResult`

#### Inherited from

[`AbstractRuleset`](../wiki/Class.AbstractRuleset).[`validate`](../wiki/Class.AbstractRuleset#validate)

#### Defined in

[ruleset/AbstractRuleset.ts:27](https://github.com/esvit/einvoicing/blob/634a3394096dbf5aa7f680dfbd6992f54306e636/src/ruleset/AbstractRuleset.ts#L27)
