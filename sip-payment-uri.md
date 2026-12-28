```text
SIP: TBD
Title: Payment URI Scheme (scruple:)
Author: Letdown2491 (@Letdown2491)
Status: Draft
Type: Standards Track
Layer: Applications
Created: 2026-12-10
License: MIT
```

# SIP-TBD: Payment URI Scheme (`scruple:`)

## 1. Summary and Motivation

A payment URI lets a website, invoice, QR code or chat message say "pay this much to this address" in a form any wallet can open. Scruple already has one in practice: ScruplePay generates `scruple:<address>?amount=<xsl>` for checkout QR codes, and the Android wallet opens `scruple:`, `scruple://`, `scruples:` and `xsl:` links with `amount`, `label` and `message` fields. The desktop wallet generates `scruple:<address>?amount=<xsl>` for its Receive QR codes when an amount is set, and reads the same links when they're pasted or scanned. The CLI doesn't support them.

Nothing defines the format, so each app has grown its own rules. They already disagree on which schemes exist, whether legacy hex addresses are allowed, and what happens with duplicate or unknown fields. This SIP writes down one format, close to Bitcoin's BIP21, that matches what ScruplePay and the desktop wallet emit today and what Android already parses, so wallets, merchants and tools can rely on it.

This is an application standard. It changes no consensus rule, wire format or node policy.

## 2. Goals and Non-Goals

**Goals**
- One canonical form for a single-recipient payment request that every Scruple wallet can open.
- Strict, simple parsing rules, so the same URI means the same payment in every wallet.
- A safe way to add fields later without older wallets misreading them.
- Compatibility with the URIs ScruplePay, the desktop wallet and the Android wallet handle today.

**Non-Goals**
- Several recipients in one URI. The CLI can send to many outputs, but a payment request names one payee.
- Invoice identifiers, expiry times or signed payment requests. Scruple transactions carry no memo, so merchants already tell payments apart by using a fresh address per invoice.
- App navigation links such as `scruple://receive`. See section 6.
- Off-chain payments such as SIP-0002 eCash. A future SIP can add fields for those.

## 3. Specification

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as described in RFC 2119.

### 3.1 Syntax

```text
scruple-uri   = "scruple:" address [ "?" params ]
address       = <Bech32m Scruple address, see 3.2>
params        = param *( "&" param )
param         = key "=" value
key           = 1*( ALPHA / DIGIT / "-" )
value         = *( unreserved / pct-encoded )
```

`unreserved` and `pct-encoded` are as defined in RFC 3986. Values are percent-encoded UTF-8.

### 3.2 Scheme and address

1. Generators MUST use the scheme `scruple:` followed directly by the address. They MUST NOT emit `scruple://`, `scruples:` or `xsl:`.
2. Parsers MUST match the scheme case-insensitively. Parsers SHOULD also accept `scruple://<address>`, ignoring the `//`, because existing apps accept it.
3. The address MUST be a valid Bech32m Scruple address: `xsl1…` (Mainnet), `txsl1…` (Testnet) or `dxsl1…` (Devnet), with a valid checksum, for either address version (`xsl1p…` single-key or `xsl1z…` multisig).
4. Generators MUST NOT use legacy hex addresses (`xsl1:<64-hex>`, `xsl2:<64-hex>`) in a URI. Parsers SHOULD reject them. Their own colon makes the URI harder to read, and Bech32m's checksum catches typos that hex does not.
5. The address MAY be all uppercase or all lowercase, but not mixed. This follows the Bech32m rules the node already enforces.
6. The address determines the network. A wallet MUST refuse a URI whose address belongs to a different network from the one the wallet is using, and MUST NOT convert the address to another network.

### 3.3 Parameters

| Key | Meaning | Rules |
|---|---|---|
| `amount` | Amount to pay, in XSL | See 3.4. Optional. |
| `label` | Name of the payee, such as a shop | Free text. Optional. |
| `message` | Note describing the payment, such as an order number | Free text. Optional. |

1. Generators MUST write keys in lowercase. Parsers SHOULD compare keys case-insensitively.
2. A key MUST NOT appear more than once. Parsers MUST reject a URI with a repeated key, even when the values match, so two wallets can never disagree about which value applies.
3. Parsers MUST ignore unknown keys, except keys that start with `req-`. A parser MUST reject a URI containing a `req-` key it does not understand. This lets later SIPs add fields that are safe to ignore, and fields that are not.
4. Generators MUST encode a space as `%20` and MUST NOT use `+` for a space. Parsers SHOULD decode `+` in `label` and `message` as a space, since some apps already produce it.
5. Parsers MUST reject a URI longer than 2,048 characters.
6. A parameter without `=` makes the URI invalid. Parsers SHOULD ignore empty parameters, such as the one a trailing `&` leaves.
7. Parsers MUST ignore a fragment (`#` and everything after it). Generators MUST NOT emit one.
8. A `label` or `message` that is empty once cleaned up under 3.5 is treated as absent.

### 3.4 Amount

```text
amount = 1*DIGIT [ "." 1*8DIGIT ]
```

1. The amount is a decimal number of XSL, using `.` as the decimal separator, with at most 8 decimal places (1 grain = 0.00000001 XSL).
2. It MUST be greater than zero and MUST NOT exceed the largest `u64` number of grains.
3. Signs, exponents, thousands separators, other decimal separators and spaces are not allowed.
4. Generators MUST write a leading digit (`0.5`, not `.5`) and SHOULD drop trailing zeros (`1.5`, not `1.50000000`). Parsers MAY accept a missing leading digit (`.5`), as the CLI and Android do today.
5. Wallets MUST convert the amount to grains with exact decimal arithmetic, never floating point.

### 3.5 Label and message

`label` and `message` come from whoever made the URI and MUST be treated as untrusted display text.

1. Wallets MUST show the full recipient address on the confirmation screen, not a shortened form, and MUST NOT let `label` stand in for it.
2. Wallets SHOULD present `label` and `message` as text supplied by the link, for example "Label (from link): Corner Café", and MUST NOT present either as a verified identity.
3. Wallets MUST remove control characters (Unicode category Cc) and format characters (Unicode category Cf) before showing either field. Format characters are invisible and include zero-width spaces and joiners, direction marks and overrides, and tag characters, any of which can make two different labels look the same. Wallets SHOULD also turn line breaks, tabs and runs of whitespace into single spaces.
4. Wallets SHOULD truncate `label` to 80 characters and `message` to 120 characters for display.
5. Wallets MAY save `label` and `message` locally, for example as a transaction note. They are never sent on chain.

### 3.6 Wallet behaviour

1. Opening a URI MUST only fill in a payment for the user to review. A wallet MUST NOT sign or broadcast a transaction because a URI was opened.
2. If a URI has no `amount`, the wallet asks the user for one.
3. A wallet that fails to parse a URI MUST tell the user why, and MUST NOT fill in a partial payment.
4. A URI MUST NOT control the transaction fee, which coins are spent, or where change goes. Wallets MUST choose these exactly as they would for a payment the user typed in, and no later SIP may add fields that set them.
5. Opening a URI MUST NOT prompt for a recovery phrase or seed. A wallet MAY ask for its passphrase to unlock. Any app that asks for a recovery phrase after a link is opened is not a genuine wallet, and documentation SHOULD tell users so.

### 3.7 QR codes

QR codes store uppercase letters and digits in a compact mode that does not include `?`, `=` or `&`. To keep codes small, generators SHOULD write the scheme and address in uppercase (`SCRUPLE:XSL1P…`), and MAY encode the parameters in a separate, mixed-case segment. Parsers MUST accept both cases for the scheme and address, as required above.

## 4. Test Vectors

All addresses use the 32-byte hash `000102…1f`. They were generated with `scruple::crypto::format_address_bech32m` and parse with `parse_address_for_network`.

| Network | Version | Address |
|---|---|---|
| Mainnet | 1 | `xsl1pqqqsyqcyq5rqwzqfpg9scrgwpugpzysnzs23v9ccrydpk8qarc0saglnse` |
| Testnet | 1 | `txsl1pqqqsyqcyq5rqwzqfpg9scrgwpugpzysnzs23v9ccrydpk8qarc0sk8md0v` |
| Devnet | 1 | `dxsl1pqqqsyqcyq5rqwzqfpg9scrgwpugpzysnzs23v9ccrydpk8qarc0sn2wlhz` |
| Mainnet | 2 | `xsl1zqqqsyqcyq5rqwzqfpg9scrgwpugpzysnzs23v9ccrydpk8qarc0s44xu7j` |

Below, `<M>` is the Mainnet version 1 address and `<T>` the Testnet one.

**Valid**

| URI | Result |
|---|---|
| `scruple:<M>` | Pay `<M>`, amount chosen by the user |
| `scruple:<M>?amount=1.5` | 150,000,000 grains |
| `scruple:<M>?amount=0.00005` | 5,000 grains (what ScruplePay emits) |
| `scruple:<M>?amount=0.00000001` | 1 grain |
| `scruple:<M>?amount=2&label=Corner%20Caf%C3%A9&message=Order%2042` | 200,000,000 grains, label "Corner Café", message "Order 42" |
| `SCRUPLE:XSL1PQQQSYQCYQ5RQWZQFPG9SCRGWPUGPZYSNZS23V9CCRYDPK8QARC0SAGLNSE?amount=1` | 100,000,000 grains to `<M>` |
| `scruple:<M>?label=Coin%E2%80%8Bbase%E2%80%8E%20Support` | Label "Coinbase Support", with the zero-width space and direction mark removed |
| `scruple:<M>?amount=1&future-field=x` | 100,000,000 grains; `future-field` ignored |
| `scruple://<M>?amount=1` | Accepted for compatibility (SHOULD) |
| `scruple:<M>?amount=.5` | Accepted by lenient parsers (MAY), 50,000,000 grains |

**Invalid**

| URI | Reason |
|---|---|
| `scruple:` | No address |
| `scruple:xsl1:000102…1f` | Legacy hex address |
| `scruple:xsl1pqqqsyqcyq5rqwzqfpg9scrgwpugpzysnzs23v9ccrydpk8qarc0saglnsf` | Bad checksum |
| `scruple:XSL1pqqqsyqcyq5rqwzqfpg9scrgwpugpzysnzs23v9ccrydpk8qarc0saglnse` | Mixed-case address |
| `scruple:<T>` in a Mainnet wallet | Wrong network |
| `scruple:<M>?amount=0` | Amount not above zero |
| `scruple:<M>?amount=-1` | Sign |
| `scruple:<M>?amount=1e3` | Exponent |
| `scruple:<M>?amount=1,5` | Comma separator |
| `scruple:<M>?amount=0.000000001` | More than 8 decimal places |
| `scruple:<M>?amount=184467440737.09551616` | More than `u64::MAX` grains |
| `scruple:<M>?amount=1&amount=1` | Repeated key |
| `scruple:<M>?req-expires=1800000000` | Unknown `req-` key |

## 5. Security Considerations

- **Wrong network.** Because the address carries its network, a Testnet URI can never pay a Mainnet address, provided wallets follow 3.2 rule 6 instead of re-encoding addresses.
- **Fake labels.** Anyone can make a link labelled "Corner Café" that pays their own address. Marking labels as supplied by the link, showing the full address and never letting a label replace it keep a fake name from hiding where the money goes.
- **Hidden characters.** Invisible format characters can make `Coin<U+200B>base` look like `Coinbase`, and direction overrides can reverse text. Removing every control and format character before display closes both.
- **Fees and change.** A link that could set the fee or the change address could drain a wallet through the confirmation screen. Section 3.6 rule 4 keeps those choices with the wallet.
- **Impostor apps.** On desktop systems and Android, any app can register as the handler for `scruple:` links and then imitate a wallet. Because a genuine wallet never asks for a recovery phrase when a link is opened (3.6 rule 5), a request for one marks the app as fake.
- **Swapped codes and lookalike addresses.** An attacker can cover a shop's QR code, change a copied link, or generate an address that shares its first and last characters with a real one. No URI format can prevent this. Showing the full address, and checking it against the payee's own device or website, is the defence.
- **Parameter pollution.** Rejecting repeated keys stops a URI from showing one amount in one wallet and another amount in another.
- **Unexpected sends.** Links can be opened by websites and other apps without the user's intent. Section 3.6 makes the user's confirmation the only way a payment happens.
- **Amount precision.** Exact decimal parsing avoids floating-point rounding that could change the amount by a grain.
- **Size.** The 2,048-character limit bounds the work a wallet does on a hostile link.

The format adds nothing on chain, so it has no effect on post-quantum security, consensus or the 51% attack model.

## 6. Compatibility

**ScruplePay** already emits canonical URIs (`format_payment_uri` in `backend/src/types.rs`). No change is needed.

**Android wallet** parses every valid vector above. To follow this SIP it would need to reject legacy hex addresses, repeated keys and unknown `req-` keys, and remove format characters from labels and messages as well as control characters. It also accepts several forms this SIP does not define:

- the schemes `scruples:` and `xsl:`;
- the path forms `scruple://pay/<addr>`, `scruple://send/<addr>`, and the `address`, `to` and `memo` keys;
- the navigation links `scruple://open`, `scruple://wallet`, `scruple://receive` and `scruple://send`.

A Bech32m address always contains the separator `1`, so none of these words can be mistaken for an address. Wallets MAY keep supporting them, but generators MUST NOT emit them as payment requests, and other wallets are not required to understand them. Section 7 asks whether they should move to a separate scheme.

Android has two parsers, and they already disagree. For a link with two different amounts, the one for tapped links refuses it, and the one for scanned QR codes uses the last amount.

**Desktop wallet** support arrived in scruple-money/scruple#67 (`gui/src/qr_uri.rs`). Its links are canonical unless the user picks a legacy address on Receive, which then goes into the link. To follow this SIP it would need to:

- stop putting legacy hex addresses in links, and reject them when it reads one;
- reject repeated keys, as it uses the last `amount` today;
- reject unknown `req-` keys, parameters without `=`, and links longer than 2,048 characters;
- ignore a fragment, which makes the amount invalid today.

It ignores `label` and `message`, which this SIP allows because both are optional. It also accepts the schemes `scruples:` and `xsl:`, and isn't registered to open `scruple:` links from other apps.

**CLI** has no URI support today. Section 8 describes the reference implementation.

## 7. Open Questions for Review

1. **Android's extra forms.** Should `scruple://open`, `scruple://receive` and similar navigation links stay under `scruple:`, or move to an app-specific scheme? Keeping them is harmless for parsing, but other wallets that register as the `scruple:` handler would receive links they cannot act on. Should `scruples:` and `xsl:` be deprecated?
2. **Legacy hex addresses.** Is "parsers SHOULD reject" right, or should it be MUST? Android accepts them today.
3. **Label limits.** Are 80 and 120 characters, taken from the Android wallet, the right display limits to standardise?

## 8. Reference Implementation and Rollout

- **`scruple` repository:** a new `src/uri.rs` module that parses and builds URIs, shared by both binaries, with these test vectors as unit tests. `scruple-gui` already has an amount field on Receive and accepts pasted and scanned URIs on Send, so it would switch to the shared parser and register as the `x-scheme-handler/scruple` handler in its `.desktop` files and as a URL type on macOS. The CLI gains `scruple send --uri <uri>`.
- **ScruplePay:** no change.
- **Android:** the parser changes listed in section 6, at the maintainer's discretion.

The draft reference implementation will be linked here once it is open as a pull request.
