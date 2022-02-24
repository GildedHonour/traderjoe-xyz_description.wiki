
#### General
```js
  function approveERC20Token(token, spender, deadline) {
    const ethers = getNamedSigner()
    const erc20 = await ethers.getContractFactory("JoeToken"); //UniswapV2ERC20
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
function addLiquidity(
  tokenA,
  tokenB,
  tokenADesired,
  tokenBDesired,
  tokenAMinimum,
  tokenBMinimum,
  to,
  deadline,
) {
    const router = await ethers.getContract("JoeRouter02"); //UniswapV2Router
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
}
```


#### Depositing assets into a LP
```js

  //used analogous to addLiquidity(...)
  //......
     await router
        .connect(await getNamedSigner("dev"))
        .removeLiquidity(
          tokenA,
          tokenB,
          amount,
          0,
          0,
          to,
          deadline
        )


```