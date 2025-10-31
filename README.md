# 🚗 GarageManager Solidity Contract

A Solidity exercise to practice **structs**, **mappings**, **dynamic arrays**, and **custom errors**, simulating a user-managed car garage system.

---

## 🎯 Objective

Create a contract named **`GarageManager`** that allows each user to manage their own collection of cars — adding, viewing, updating, and resetting their garage.

---

## 🧱 Contract Overview

### 🗂️ State Variables

- `mapping(address => Car[]) public garage`
  - Stores a **list of cars** for each user, indexed by their address.

---

### 🚘 Car Struct

Define a struct called **`Car`** with the following properties:

| Property | Type | Description |
|-----------|------|-------------|
| `make` | `string` | Car manufacturer (e.g., Toyota, Tesla) |
| `model` | `string` | Model name (e.g., Corolla, Model S) |
| `color` | `string` | Car color |
| `numberOfDoors` | `uint` | Number of doors on the car |

---

## 🧩 Functions

### 1️⃣ `addCar(string memory _make, string memory _model, string memory _color, uint _numberOfDoors)`
- Uses `msg.sender` as the key.
- Creates a new `Car` struct with the provided details.
- Adds it to the sender’s garage.

---

### 2️⃣ `getMyCars()`
- Returns an array of all cars **owned by the calling user**.

---

### 3️⃣ `getUserCars(address _user)`
- Returns all cars owned by the specified `_user` address.
- Useful for viewing another user’s garage.

---

### 4️⃣ `updateCar(uint _index, string memory _make, string memory _model, string memory _color, uint _numberOfDoors)`
- Updates the car at position `_index` in the sender’s garage.
- If `_index` is invalid (no car at that position), revert with:
  ```solidity
  error BadCarIndex(uint index);
