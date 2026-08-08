# Vending Machine Controller using Verilog HDL

## Overview
This project implements a vending machine controller using Verilog HDL.
The controller is designed using a Finite State Machine (FSM).

## Features
- Coin detection
- Product selection
- Amount calculation
- Product dispensing
- Change return
- Reset operation

## Design
The vending machine accepts coins:
- 5 units
- 10 units

Product price:
- 15 units

## FSM States

| State | Description |
|------|-------------|
| IDLE | Waiting for coins |
| FIVE | 5 units inserted |
| TEN | 10 units inserted |
| DISPENSE | Product released |
| CHANGE | Extra amount returned |

## Files

