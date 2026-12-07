# Test a Terraform module’s output contract

## Objectives

Practice testing a stable output and an input validation rule using `terraform test`. This exercise requires Terraform 1.6 or later and no cloud credentials or external providers.

1. In an empty directory, create a module with a string input named `stage`. Accept only `sandbox` and `production`.
2. Add a string output named `queue_name`. It should return `orders-sandbox` or `orders-production` based on the input.
3. In `tests/contract.tftest.hcl`, write a plan-mode test that sets `stage` to `production` and checks that the output is exactly `orders-production`.
4. Add a second plan-mode test with `stage = "unknown"`. Make it pass only when the input validation rule rejects that value.
5. Run `terraform init` and `terraform test`. Then temporarily change the output prefix to `tasks-` and run the tests again. Which test catches the change? Restore the original prefix.

## Solution

[View the solution](solution.md).
