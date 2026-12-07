# Test a Terraform module’s output contract

## Solution

Create `main.tf`:

```hcl
variable "stage" {
  type = string

  validation {
    condition     = contains(["sandbox", "production"], var.stage)
    error_message = "Stage must be sandbox or production."
  }
}

output "queue_name" {
  value = "orders-${var.stage}"
}
```

Create `tests/contract.tftest.hcl`:

```hcl
run "preserve_production_name" {
  command = plan

  variables {
    stage = "production"
  }

  assert {
    condition     = output.queue_name == "orders-production"
    error_message = "The production queue name changed."
  }
}

run "reject_unknown_stage" {
  command = plan

  variables {
    stage = "unknown"
  }

  expect_failures = [var.stage]
}
```

```sh
terraform init
terraform test
```

Both tests should pass. Changing `orders-` to `tasks-` makes `preserve_production_name` fail; `reject_unknown_stage` still passes because the input validation has not changed. Restore `orders-` after the experiment. Unlike `terraform validate`, the plan-mode test checks the output for a specific input. Neither test creates a queue.
