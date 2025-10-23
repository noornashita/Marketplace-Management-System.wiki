Coding Standards: (PHP – Second-Hand Marketplace Management System) 

Naming Conventions 

Variable Name: 

Variable name should be in lower case. For multiple-word variables, use 
“lower_case_with_underscores”. Use meaningful and descriptive names. For Boolean type 
variable, start with “is/has/have”. 

Examples: 

$price_of_item;   
$user_email;   
$is_verified = true;   
$has_discount = false;  
 
Constants Name: 

Constants are usually defined in all capital letters with underscores separating words. 
They are declared using the define() function or the const keyword.
 
Examples: 

define("MAX_UPLOAD_SIZE", 10);   
const DEFAULT_ROLE = "buyer";   

Function / Method Name: 

Function or method names should be written in lower case. 
For multiple-word names, use “lower_case_with_underscores”. 
Use action verbs for clarity. 

Example: 

function get_user_data() {   
echo "Fetching user data...";   
} 

Class Name: 

Class names should use Pascal Casing (each word capitalized). 
Class name should clearly describe its purpose.
 
Example: 

class ProductManager {   
public $product_name;   
} 

File and Folder Names: 

File and folder names should be in lower case and, if needed, use underscores to separate 
words. 

Examples: 

controllers/   
models/   
views/   
product_controller.php   
user_model.php   

Database Table and Column Names:
 
Table and column names should be in lower case with underscores separating words. 
Table names should be plural. 

Examples: 

users, products, orders   
user_id, product_name, created_at 
  
Exception Names: 

Exception classes should follow Pascal Casing and end with the word “Error”. 

Example: 

class DatabaseError extends Exception {}   
class ValidationError extends Exception {}   

Indentation: 

Use 4 spaces per indentation level. 
Do not use tabs. 
Keep code blocks neatly aligned. 

Example:
 
if ($is_verified && $has_stock) {   
process_order();   
} else {   
show_error("Out of stock");   
} 

Commenting: 

Add comments for logic, not for obvious statements. 
Use PHPDoc style for functions and classes.
 
Example: 

/** 
* Get all verified users. 
* @return array 
*/ 
function get_verified_users() { 
} 

Security & Database Handling: 

 Always use prepared statements to avoid SQL injection. 
 Escape all output data using htmlspecialchars(). 
 Never store passwords as plain text (use password_hash()). 

Example: 

$stmt = $conn->prepare("SELECT * FROM users WHERE email = ?"); 
$stmt->bind_param("s", $email); 
$stmt->execute(); 
 
HTML / CSS / JS Naming: 

 HTML IDs: camelCase → userCard, chatBox 

 CSS Classes: kebab-case → .user-profile, .product-card
 
 JavaScript Variables: camelCase → updateCart(), sendMessage() 
 
Coding Example: 

class Product { 

    private $product_name; 

    private $product_price; 

    public function __construct($name, $price) { 

        $this->product_name = $name; 

        $this->product_price = $price; 

    } 

    public function get_product_info() { 

        return $this->product_name . " - $" . $this->product_price; 

    } 
}




[Coding Standard.pdf](https://github.com/user-attachments/files/23059990/Coding.Standard.pdf)
