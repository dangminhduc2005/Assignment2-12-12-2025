# CHT2520 Assignment 1 — Recipe Manager (Laravel)   
**Student: Minh Duc Dang (u2452551)**

## 1. Introduction

For this assignment, I created a **Recipe Management Web Application** using the Laravel framework (version 11) and MySQL.  
Scenario: This app is a "Recipe Manager": a single `recipes` table stores recipe entries (name, description, ingredients, instructions and prep time). The UI allows users to list, search, paginate, create, edit, view and delete recipes.

Each recipe contains:
- Name  
- Description  
- Ingredients  
- Instructions  
- Preparation time (minutes) 

This application demonstrates core Laravel concepts including:
- Models  
- Views  
- Controllers  
- Routes  
- Blade templating  
- Validation  
- Eloquent ORM  
- Pagination  
- Seeders & Migrations  
- Blade Components  

The UI is fully styled with **custom CSS** (no frameworks), following good usability practices such as readability, spacing, and colour contrast.

Key files to inspect
- `routes/web.php` — resource routes for `recipes`.
- `app/Http/Controllers/RecipeController.php` — request handling, search, pagination, validation and CRUD logic.
- `app/Models/Recipe.php` — Eloquent model, `fillable` fields.
- `database/migrations/2025_11_16_135416_create_recipes_table.php` — single-table schema.
- `database/seeders/RecipeSeeder.php` — sample data for marking.
- `resources/views/components/recipe-card.blade.php` and `resources/views/recipes/*.blade.php` — blade views and a reusable component.
- `public/css/style.css` — application styling for desktop.
- 
---

## 2. MVC Design Pattern in the Application - Brief mapping and examples

Laravel uses the **Model–View–Controller (MVC)** architecture.  
Below is how my application uses each layer.

---

### **Model (Data Layer)**  
The model represents the database table and handles interaction through Eloquent.

**File:** `app/Models/Recipe.php`

```php
class Recipe extends Model
{
    protected $fillable = [
        'name',
        'description',
        'ingredients',
        'instructions',
        'prep_time',
    ];
}
```
These fields can be safely mass-assigned when creating or updating a recipe.

**Example of model usage in the controller:**

```php
Recipe::create($validated);
```

---

### **View (Presentation Layer)**  

Views are responsible for displaying information.  
All views are stored in:

```
resources/views/recipes/
```

**A reusable Blade component renders each recipe card:**

```blade
<x-recipe-card :recipe="$recipe" />
```

This reduces repeated HTML and demonstrates good use of Blade components.

---

### **Controller (Logic Layer)**  

Controllers act as the middle layer between the Model and View.

**File:**  ```app/Http/Controllers/RecipeController.php```

**The database query for search + pagination is inside the index() method:**

```php
$recipes = Recipe::when($search, function ($query, $search) {
        return $query->where('name', 'LIKE', '%' . $search . '%')
                     ->orWhere('description', 'LIKE', '%' . $search . '%');
    })
    ->orderBy('name')
    ->paginate(5)
    ->withQueryString();
```

This demonstrates:

- conditional filtering

- alphabetical sorting

- pagination

- keeping the search term while switching pages

**Validation in the store() and update() methods uses Laravel’s validation system:**

```php
$validated = $request->validate([
    'name' => 'required|min:3',
    'description' => 'required|min:5',
    'ingredients' => 'required|min:5',
    'instructions' => 'required|min:5',
    'prep_time' => 'required|integer|min:1',
]);

```


---

### **How MVC Works Together**

A full request cycle in this app looks like this:

- **Routes**:

```php
Route::resource('recipes', RecipeController::class);
```
This automatically creates all CRUD routes.

- **Controller**: retrieves data with optional search filtering:

```php
Recipe::when($search, fn($q) => $q
    ->where('name','LIKE','%'.$search.'%')
    ->orWhere('description','LIKE','%'.$search.'%'))
    ->paginate(5)
    ->withQueryString();
```

- **Model**: stores fillable fields:

```php
protected $fillable = [...];
```

- **Views**: uses components for clear layout:

```blade
<x-recipe-card :recipe="$recipe" />
```

Together, these layers create a clean, maintainable, structured application.

---

## 3. Database Design & Normalisation

This project uses a single recipes table designed to follow **First Normal Form (1NF)**.

Migration structure:

```php
Schema::create('recipes', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description');
    $table->text('ingredients');
    $table->text('instructions');
    $table->integer('prep_time');
    $table->timestamps();
});
```

This satisfies 1NF because:

- all values are atomic

- no repeating fields

- a unique primary key exists

- structure is clear and non-redundant

I also included a **Seeder**, allowing the marker to instantly load sample data using:

```css
php artisan migrate --seed
```


## 4. Good Practices Used

### ✔ **Normalised Database Table (1NF)**  

All fields store atomic values. No repeating groups.  
Migration file defines structure clearly and cleanly.

---

### ✔ **Server-side Validation (Laravel)**  

All user input is validated before database storage. This improves security and ensures data quality.

---

### ✔ **Blade Components for Reusability**

The recipe card component enhances maintainability and avoids duplicated HTML.

---

### ✔ **Seeder + Migration**

The project includes seeders so the marker can load sample data easily:

```
php artisan migrate --seed
```

This ensures the app can be immediately tested during marking.

---

### ✔ **Pagination & Search (Extra Credit)**  

Implemented features beyond basic CRUD:

- Pagination prevents long lists  
- Search makes the app more usable  

Both follow Laravel best practices.

---

### ✔ **Custom CSS (No frameworks)**  
Fully handwritten CSS meets assignment rules:

- readable  
- consistent spacing  
- good contrast  
- responsive to desktop resolution (1366×768)  

---

## 5. Conclusion

This project demonstrates full understanding of the Laravel MVC pattern and includes all required functionality:

- CRUD operations  
- Migrations  
- Seeders  
- Pagination  
- Search  
- Validation  
- Blade components  
- Good UI/UX design  
- Clean styling  
- Good practices  

The application is easy to use, visually clean, and technically sound, fulfilling all assignment requirements and optional enhancements.

