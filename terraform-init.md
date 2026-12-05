terraform init : before creating your infrastructure terraform initializes , downloading all provider and modules required . 

It downloads and stores the provider and modules in a hidden 
    .terraform directory 

It also creates a .terraform.lock.hcl file that tracks the provider versions used in your workspace ensuring consistency between runs 