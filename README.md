# ERC20-Buyback-Burn-ETH-Buy-Token-
ERC20 Buyback (Burn ETH → Buy Token)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract Buyback {
    IERC20 public token;

    constructor(address _token) {
        token = IERC20(_token);
    }

    function buyback(uint256 amount) public payable {
        token.transferFrom(msg.sender, address(this), amount);
    }
}
