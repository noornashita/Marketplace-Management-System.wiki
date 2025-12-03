# Introduction:

Unit testing is a software testing method that focuses on validating individual components of the system—such as functions, classes, or modules—to ensure they work as expected. In the Second-Hand Marketplace System, unit tests help maintain code quality, reduce bugs, and make future modifications safer and easier.

# Objectives:

* Verify correctness of core functions.

* Ensure reliability.

* Detect errors early, reducing debugging time.

* Support refactoring, making it easier to improve code later.

* Improve documentation.


# Tools:

We use PHPUnit as the testing framework for PHP-based components.

# Basic PHP Function Example:

Here is a short snippet of a function that calculates the total costs of items in a cart:

```php
<?php

class Cart {

    public function calculateTotal($items) {
        $total = 0;

        foreach ($items as $item) {
            $total += $item["price"] * $item["quantity"];
        }

        return $total;
    }
}


# Basic PHPUnit Test Example:

This test checks whether the calculateTotal() function returns the correct value.

```php
<?php
use PHPUnit\Framework\TestCase;
require_once "Cart.php";

class CartTest extends TestCase {

    public function testCalculateTotal() {
        // Arrange
        $items = [
            ["price" => 100, "quantity" => 2],  // 200
            ["price" => 50, "quantity" => 1]    // 50
        ];

        $cart = new Cart();

        // Act
        $total = $cart->calculateTotal($items);

        // Assert
        $this->assertEquals(250, $total);
    }
}

