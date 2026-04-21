# Simple-Referral-System
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract ReferralSystem {
    mapping(address => address) public referrer;
    mapping(address => uint256) public referralCount;

    event Referred(address indexed user, address indexed referrer);

    function registerWithReferral(address _referrer) public {
        require(referrer[msg.sender] == address(0), "Already registered");
        require(_referrer != msg.sender, "Cannot refer yourself");
        referrer[msg.sender] = _referrer;
        referralCount[_referrer]++;
        emit Referred(msg.sender, _referrer);
    }

    function getMyReferrer() public view returns (address) {
        return referrer[msg.sender];
    }
}
