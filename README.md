<!-- add centered logo at top -->
<p align="center">
  <img src="https://avatars.githubusercontent.com/u/57671822?s=200&v=4" alt="zama logo" width="120" />
</p>



### Install zama-lib

Install this repo as a Foundry library into your project using forge:

```shell
# clone into your project's lib/ directory
$ forge install https://github.com/jamesatomc/zama-lib.git

```

Once installed the library will live under lib/zama-lib. Import from your contracts or tests like:

```solidity
import {FHE, euint32, externalEuint32} from "lib/zama-lib/src/FHE.sol";
import {SepoliaConfig} from "lib/zama-lib/src/ZamaConfig.sol";
```

To update later:

```shell
$ forge update
```
