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
    await run("erc20:approve", { token: tokenA, spender: router.address });
    await run("erc20:approve", { token: tokenB, spender: router.address });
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