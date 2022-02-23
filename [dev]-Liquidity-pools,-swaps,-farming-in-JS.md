#### General
```js
  function approveERC20Token(token, spender, deadline) {
    const ethers = getNamedSigner()
    const erc20 = await ethers.getContractFactory("UniswapV2ERC20");
    const slp = erc20.attach(token);
    await (
      await slp.connect(await getNamedSigner("dev")).approve(spender, deadline);
    ).wait();
  }
```

#### Liquidity pools (LP)

```js
// TODO may not be accurate
// taken from -- ./tasks/index.js > task("router:add-liquidity", "Router add liquidity")

  function createLP(
      tokenA,
      tokenB,
      tokenADesired,
      tokenBDesired,
      tokenAMinimum,
      tokenBMinimum,
      to,
      deadline,
  ) {
    const router = await ethers.getContract("UniswapV2Router");
    await approveERC20Token(tokenA, router.address);
    await approveERC20Token(tokenB, router.address);
    await (
      await router
        .connect(await getNamedSigner("dev"))
        .addLiquidity(
          tokenA,
          tokenB,
          tokenADesired,
          tokenBDesired,
          tokenAMinimum,
          tokenBMinimum,
          to,
          deadline
        )
    ).wait();
  });

```


#### Depositing assets into a LP

#### Yielding and Farming


#### Doing swaps