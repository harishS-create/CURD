# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:02 DECEMBER 2026
## AIM

To develop a simple CRUD (Create, Read, Update, Delete) web application using Django and HTML to manage student records.

### Step 1: Fork and clone the repository
Fork the GitHub repository, then clone it.
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```
### Step 2: Create a virtual environment and install Django
```bash
python -m venv venv
source venv/bin/activate      
pip install django
```
### Step 3: Create the Django project and application
```bash
django-admin startproject studentproject .
python manage.py startapp students
```
### Step 4: Register the app
Add `'students'` to `INSTALLED_APPS` in `studentproject/settings.py`.
### Step 5: Create the Student model
In `students/models.py`, define the `Student` model with the fields name, email, age and course.

### Step 6: Create the form
Create `students/forms.py` with a `StudentForm` (ModelForm) for the Student model.

### Step 7: Write the views
In `students/views.py`, create four views:
- `student_list` : Read
- `student_create` : Create
- `student_update` : Update
- `student_delete` : Delete

### Step 8: Configure the URLs
- Create `students/urls.py` with the routes `/`, `/add/`, `/edit/<id>/`, `/delete/<id>/`.
- Include them in `studentproject/urls.py` using `include('students.urls')`.

### Step 9: Create the HTML templates
Inside `students/templates/students/`, create:
- `base.html`
- `student_list.html`
- `student_form.html`
- `student_confirm_delete.html`

### Step 10: Run migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 11: Run the server
```bash
python manage.py runserver
```
Open **http://127.0.0.1:8000/** in the browser.

### Step 12: Perform the CRUD operations
1. **Create** : Click *Add Student*, fill the form and save.
2. **Read** : View all students in the list page.
3. **Update** : Click *Edit*, modify the details and save.
4. **Delete** : Click *Delete* and confirm.

### Step 13: Push the code to GitHub
```bash
git add .
git commit -m "Add Django student CRUD app with output screenshots"
git push origin main
```

## OUTPUT
### Student List (Empty)
![Empty List](output/01_empty_list.png)

### Add Student
![Add Student](output/02_add_student.png)

### List After Adding
![List After Add](output/03_list_after_add.png)

### Edit Student
![Edit Student](output/04_edit_student.png)

### List After Update
![List After Update](output/05_list_after_update.png)

### Delete Confirmation
![Delete Confirmation](output/06_delete_confirm.png)

### List After Delete
![List After Delete](output/07_list_after_delete.png)


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


