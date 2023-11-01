# Variable formate
- Input variable
- Output vriable

## Input variable
- Define as
```
variable "name" {}
teraform apply  -var variable_name = "value" 
```

### Types of variable
- String
- List
- Bool
- Map

#### String
```
variable "template" {
  type = string
  default = "abcd"
}
```
Access the string variable
```
storage = var.template
```

### list
```
variable "user" {
  type = list
  default = ["root","user1","user2"]
}
```
Access the list
```
root = var.user[0]
