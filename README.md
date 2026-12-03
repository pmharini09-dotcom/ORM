# Ex02 Django ORM Web Application
## Name: Harini P
## Ref no: 26017947
##Date :30\11\2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
```
    from django.contrib import admin
    from .models import Employee

    @admin.register(Employee)
    class EmployeeAdmin(admin.ModelAdmin):
        list_display = ('name', 'email', 'department', 'salary', 'joining_date')

```
## OUTPUT

<img width="1847" height="1025" alt="Screenshot 2026-12-03 102421" src="https://github.com/user-attachments/assets/e4601425-bfbd-4d71-91da-97bd463cbaad" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
