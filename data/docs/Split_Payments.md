
# Split Payments Module

## Overview

The Split Payments module provides functionality to handle payment transactions that are split across multiple payment methods. This is particularly useful for scenarios where customers want to combine multiple payment methods, such as using multiple gift cards along with one non-gift card payment method to complete a purchase.

## Key Components

### Core Structures

#### `SplitPaymentResponseData`
A structure that holds the response data for split payment operations:
- `primary_payment_response_data`: The response from the primary payment method execution
- `secondary_payment_response_data`: A vector of responses from secondary payment methods

The structure includes a `get_intent_status()` method that determines the overall payment intent status based on the statuses of all payment attempts.

#### Payment Method Types
The module primarily supports:
- **Gift Cards**: Multiple gift cards can be used in a single transaction
- **Non-Gift Card Payment Methods**: At most one non-gift card payment method is allowed per split payment transaction

### Core Functions

#### `get_payment_method_amount_split`
This function calculates how to distribute the payment amount across different payment methods:
- Validates that at most one non-gift card payment method is provided
- Fetches balances for gift card payment methods from Redis
- Allocates amounts to gift cards first (using their available balances)
- Uses non-gift card payment method for any remaining amount

#### `split_payments_execute_core`
The main execution function that orchestrates the split payment flow:
- Validates that the payment intent supports split payments
- Creates an attempt group ID to track all related payment attempts
- Executes payment methods in sequence (non-gift card first if present, then gift cards)
- Handles partial failures and maintains proper payment intent status
- Aggregates responses from all payment attempts

#### `create_domain_model_for_split_payment`
Creates domain models for individual payment attempts within a split payment transaction (available with v2 feature).

## Architecture and Data Flow

```mermaid
graph TD
    A[Payment Confirm Request] --> B{Split Payment Enabled?}
    B -->|No| C[Standard Payment Flow]
    B -->|Yes| D[Validate Payment Intent]
    D --> E[Generate Attempt Group ID]
    E --> F[Get Payment Method Amount Split]
    F --> G[Fetch Gift Card Balances]
    G --> H[Allocate Amounts to Payment Methods]
    H --> I[Execute Primary Payment Method]
    I --> J{Payment Successful?}
    J -->|Yes| K[Execute Secondary Methods]
    J -->|No| L[Mark Intent as Failed]
    K --> M{All Payments Success?}
    M -->|Yes| N[Mark Intent as Success]
    M -->|No| O[Mark Intent with Mixed Status]
```

## Key Features

### Payment Method Validation
- Enforces the constraint of at most one non-gift card payment method
- Validates that all gift card payment methods contain valid gift card data

### Balance Management
- Fetches real-time balances for gift cards from Redis
- Allocates payment amounts intelligently to maximize gift card usage
- Falls back to non-gift card payment method for any remaining balance

### Status Coordination
- Maintains proper payment intent status across all payment attempts
- Prevents premature success marking until all attempts are complete
- Handles partial failures gracefully

### Attempt Grouping
- Groups related payment attempts under a single group ID
- Enables tracking of all related attempts for a split payment transaction

## Usage

The split payments functionality is triggered when a payment confirm request includes multiple payment method data entries. The system automatically:
1. Detects the split payment scenario
2. Validates the payment methods
3. Calculates the optimal allocation of amounts
4. Executes payment methods sequentially
5. Aggregates results and updates the payment intent status

## Error Handling

The module includes comprehensive error handling for:
- Invalid payment method combinations
- Missing required payment data
- Insufficient gift card balances without fallback payment method
- Payment processing failures at any stage

## References

- [hyperswitch/crates/router/src/core/split_payments.rs](hyperswitch/crates/router/src/core/split_payments.rs) - Core implementation of split payments logic