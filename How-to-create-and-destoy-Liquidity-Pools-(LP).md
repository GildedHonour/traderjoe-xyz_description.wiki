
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


To create a LP, the steps are:
1) choose 2 tokens to create a LP of
2) approve those 2 tokens `tokenA.approve(...)` 
3) create a LP of those tokens by adding liquidity of the 2 token; `router02.addLiquidity(...)`


**create a new LP**
```js

// TODO due to lack of documentation and examples, this may not be accurate
// it has to be tested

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


**destroy an existing LP**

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