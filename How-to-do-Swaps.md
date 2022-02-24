#### Swaps


```js

    const router = await ethers.getContract("JoeRouter02");
    await approveERC20Token(tokenA, router.address);
    await approveERC20Token(tokenB, router.address);

/*
todo:
    * Router02.swapAVAXForExactTokens()
    * Router02.swapExactAVAXForTokens()
    * Router02.swapExactTokensForTokens()
    * Router02.swapTokensForExactTokens()


*/   


```