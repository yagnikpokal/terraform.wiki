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
```

### map

```
variable "plans" {
  type = map()
  default = {
    "5USD"="1XCPU-1GB"
    "10USD"="2XCPU-2GB"
    "15USD"="15XCPU-16GB"
  }
}
```

How to access the map

```
accessmap = var.plans[5USD]
```

### Bool

```
variable "set_password" {
    type = bool
    default = false
}
```

How to access the variable

```
check_password = var.ser_password
```

By defaut the calue is set to the false we can change that by using the below command

```
terraform apply -var set_password="true"
```

# Output variable
- Provides the convinient way to get use full information of the infrastructure

```
output "ip" {
  value = uploadserver.ip
}
```