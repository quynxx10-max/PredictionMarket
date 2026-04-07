# PredictionMarket
PredictionMarket.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract PredictionMarket {
    string public eventName;
    uint256 public yesVotes;
    uint256 public noVotes;
    bool public resolved;

    constructor(string memory _eventName) {
        eventName = _eventName;
    }

    function voteYes() public payable {
        require(!resolved, "Already resolved");
        yesVotes += msg.value;
    }

    function voteNo() public payable {
        require(!resolved, "Already resolved");
        noVotes += msg.value;
    }

    function resolve(bool _yesWins) public {
        require(!resolved, "Already resolved");
        resolved = true;
        if (_yesWins) {
            payable(msg.sender).transfer(yesVotes * 2); // Giả lập thưởng
        } else {
            payable(msg.sender).transfer(noVotes * 2);
        }
    }
}
