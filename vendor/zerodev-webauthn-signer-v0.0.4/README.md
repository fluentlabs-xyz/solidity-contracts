# ZeroDev `WebAuthnSigner` v0.0.4: the deployed source set

The ten Solidity files in this directory compile to the runtime code of ZeroDev's
`WebAuthnSigner` v0.0.4, the contract at `0x65DEeC8fEe717dc044D0CFD63cCf55F02cCaC2b3` on Ethereum
and on Fluent testnet (chain 20994).

They are kept here because no public ZeroDev commit holds this exact source set. A commit of this
repository that contains this directory is therefore the source commit that the Fluent Connect
module manifest names for the `webauthn_signer` role.

Nothing in this repository imports or deploys these files. They are outside `contracts/`, so
`forge build` does not compile them. Do not edit them: any change breaks the reproduction below.

## The contract

| | |
| --- | --- |
| Address | `0x65DEeC8fEe717dc044D0CFD63cCf55F02cCaC2b3` |
| Runtime code | 5191 bytes, keccak256 `0x62b28fd017f103166adc173fd9c173ff3f74238bcf1646fcca69bed4630f7380` |
| Contract | `src/WebAuthnSigner.sol:WebAuthnSigner` |
| Ethereum creation | `0x5d650ef3cbf813886797b77b6760cac4a5a6352d06ec2c4fa9fd8ec2bb14531e`, 2025-09-18 |
| Fluent testnet creation | `0xc89d0300ada9ff4eb58a996e409903eeb1669a5fc3f2dd623f3789e716cabc1d`, block 20050106 |
| Compiler | solc 0.8.30, via IR, optimizer 20000 runs, EVM version `london`, metadata hash `none` |

The contract has no constructor arguments and no immutables, so the runtime code is the same on
every chain.

## Reproduce

Run from this directory with solc 0.8.30:

```sh
solc --base-path . \
  kernel/=lib/kernel/ openzeppelin-contracts/=lib/openzeppelin-contracts/ \
  --via-ir --optimize --optimize-runs 20000 --evm-version london --metadata-hash none \
  --bin-runtime src/WebAuthnSigner.sol
```

Take the hex printed under `src/WebAuthnSigner.sol:WebAuthnSigner` and compare its hash with the
deployed code:

```sh
cast keccak 0x<hex from solc>
cast keccak "$(cast code 0x65DEeC8fEe717dc044D0CFD63cCf55F02cCaC2b3 --rpc-url <rpc>)"
```

Both must print `0x62b28fd017f103166adc173fd9c173ff3f74238bcf1646fcca69bed4630f7380`.

## Where each file comes from

The files are the ones Sourcify holds as verified for this address on Ethereum. Nine of them are
byte-for-byte equal to a file in a public upstream commit; `git hash-object <file>` prints the
blob id in the table, and the same blob is in the named commit.

| File here | Upstream commit | Path there | Git blob |
| --- | --- | --- | --- |
| `lib/kernel/src/interfaces/IERC7579Modules.sol` | `zerodevapp/kernel` `cd697c7e21715d015e0643af22310a99aa17433b` (tag `v3.3`) | `src/interfaces/IERC7579Modules.sol` | `0f9d51b8e28ac7493c3a79c0b3f62e912c481778` |
| `lib/kernel/src/interfaces/PackedUserOperation.sol` | same | `src/interfaces/PackedUserOperation.sol` | `7d455b2727bd61bde983d2d6d6e178084464934a` |
| `lib/kernel/src/sdk/moduleBase/SignerBase.sol` | same | `src/sdk/moduleBase/SignerBase.sol` | `026dad3ae78dd5b729ecf7aea7d31704cba160ef` |
| `lib/kernel/src/types/Constants.sol` | same | `src/types/Constants.sol` | `0d2ed12fbcfacd6669937e4d8f8b8764214b078d` |
| `lib/kernel/src/types/Types.sol` | same | `src/types/Types.sol` | `788faadfc1572d719c738447db62980ea07e9d7a` |
| `lib/openzeppelin-contracts/contracts/utils/Base64.sol` | `OpenZeppelin/openzeppelin-contracts` `c64a1edb67b6e3f4a15cca8909c9482ad33a02b0` (tag `v5.4.0`) | `contracts/utils/Base64.sol` | `d9b09ec0dd18cf994f4fe93d8f05510657ef8f69` |
| `src/Base64URL.sol` | `zerodevapp/kernel-7579-plugins` `e418592ba1ddbcd7a0cbe4cc61e9a422fdf3cf12` | `src/utils/Base64URL.sol` | `f6d049982d77e351b3e53ff54807ace21f042ecd` |
| `src/P256.sol` | same | `src/utils/P256.sol` | `53f064dbe6948847bba7d1b2c94f19dff8533a78` |
| `src/WebAuthn.sol` | same | `src/utils/WebAuthn.sol` | `85708b8f4acef65c8e9ea17bbce817eab0ea3ad5` |
| `src/WebAuthnSigner.sol` | same, with five import lines changed | `src/signers/webauthn/WebAuthnSigner.sol` (blob `bc0f1ecd114ce50854aa5abc2ef4d2b91fbc8a2f`) | `33c0e5d4c9eb6ff840e3a149535190addf34ef58` |

`src/WebAuthnSigner.sol` is the one file with no upstream blob. It differs from the upstream file
only in lines 5 to 9, the imports, which here point at Kernel `v3.3` instead of the plugins
repository's own copies:

```diff
-import "src/base/SignerBase.sol";
-import {SIG_VALIDATION_SUCCESS_UINT, SIG_VALIDATION_FAILED_UINT} from "src/types/Constants.sol";
-import {PackedUserOperation} from "account-abstraction/interfaces/PackedUserOperation.sol";
-import {ERC1271_MAGICVALUE, ERC1271_INVALID} from "src/types/Constants.sol";
-import {WebAuthn} from "src/utils/WebAuthn.sol";
+import "kernel/src/sdk/moduleBase/SignerBase.sol";
+import {SIG_VALIDATION_SUCCESS_UINT, SIG_VALIDATION_FAILED_UINT} from "kernel/src/types/Constants.sol";
+import {PackedUserOperation} from "kernel/src/interfaces/PackedUserOperation.sol";
+import {ERC1271_MAGICVALUE, ERC1271_INVALID} from "kernel/src/types/Constants.sol";
+import {WebAuthn} from "./WebAuthn.sol";
```

The upstream commit itself does not build the deployed code: it was made on 2025-11-04, after the
deployment, and compiles the contract against the plugins repository's own `SignerBase`, which
gives 5100 bytes instead of 5191.

## Licences

Each file keeps its own SPDX header and is redistributed unchanged under that licence. The licence
texts, copied from the upstream commits named above, are in `LICENSES/`:

| Files | Licence text |
| --- | --- |
| `src/*.sol` | `LICENSES/MIT-zerodev-kernel-7579-plugins.txt` |
| `lib/kernel/src/**`, except the file below | `LICENSES/MIT-zerodev-kernel.txt` |
| `lib/kernel/src/interfaces/PackedUserOperation.sol` (header `GPL-3.0`) | `LICENSES/GPL-3.0.txt`, from `eth-infinitism/account-abstraction` `v0.7.0`, where the interface originates |
| `lib/openzeppelin-contracts/contracts/utils/Base64.sol` | `LICENSES/MIT-openzeppelin-contracts.txt`, and `LICENSES/MIT-brechtpd-base64.txt` for the implementation the file credits |
