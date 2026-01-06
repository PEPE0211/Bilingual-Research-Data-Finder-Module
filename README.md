# Finder Module

**Original Creators:**  
Cornell Data Management Service Group  
Cornell Information Technologies Custom Development Group  

This software is shared free of cost and with no restrictions on re-use or modification. The code is provided **“as is”**, without warranty of any kind.

---

## Overview

The Finder module is a decision-support tool that helps users choose among a set of complex alternatives. By selecting criteria in a sidebar, users can interactively narrow down options. Ineligible results are greyed out, and the remaining eligible results can be compared side-by-side in a detailed characteristics table.

---

## Installation (Manual)

Since this module is hosted on a Git repository, follow these steps to install it manually:

1. **Download**  
   Clone the repository or download the source code as a `.zip` file.

2. **Directory**  
   Place the module folder into your Drupal installation:
```   
/web/modules/custom/finder
```

3. **Permissions**  
Ensure your web server user (e.g. `www-data`) has read permissions for the directory.

4. **Enable**  
Go to **Extend** (`/admin/modules`) in your Drupal admin dashboard, locate **Finder**, and click **Install**.

---

## Setup & Data Architecture

### 1. Taxonomy Configuration

The module relies on two specific vocabularies:

#### Control Type
- Create a vocabulary named `control_type`
- Add two terms:
- `checkbox`
- `radio`

#### Facets
- Create a vocabulary named `facets` with a two-level hierarchy:
- **Level 1 (Questions):**  
 Each parent term represents a question. Assign it a control type (`checkbox` or `radio`) via the provided field.
- **Level 2 (Choices):**  
 Child terms under each question represent the selectable answers.

---

### 2. Service Content Type

Services are the items being compared.

- **Facet Matches**  
Use this field to link the service to the taxonomy choices it satisfies.

- **Service Paragraphs**  
Data for the comparison table is stored in a Paragraph type called `service_paragraphs`.  
Customize its fields at:
```
/admin/structure/paragraphs_type/service_paragraphs/fields
```


Example categories:
- Security
- Storage
- Cost

- **Help Service (Required)**  
Create one Service node titled **“Help”**.  
Fill the paragraph fields with descriptions of what each category means.  
This content populates the **info (“i”) icons** in the comparison table headers.

---

## Bilingual Support & Header Management

To support multi-domain bilingualism (e.g. English and French) and simplify header management, the module uses a **Settings Content Type** approach.

### 1. Create the Settings Content Type

1. Go to **Structure → Content types → Add content type**
2. Create a content type named **Finder Settings**
3. Add **Text (plain)** or **Text (long)** fields for each interface string:
 - `field_finder_title`
 - `field_finder_subtitle`
 - `field_finder_question_header`
 - `field_finder_service_header`
 - `field_finder_chart_header`
4. Enable **Content Translation** for this type at:
```
/admin/config/regional/content-language
```


---

### 2. Create the Settings Node

1. Create **one** node of the **Finder Settings** content type.
2. Fill in the English text.
3. Note the **Node ID** from the URL (e.g. `node/123`).
4. Use the **Translate** tab on the node to add the French versions.

---

### 3. Update the Controller

Open:
```
src/Controller/FinderController.php
```

Update the `$settings_node_id` variable with your Settings node ID:

```php
$settings_node_id = 123; // Replace with your Node ID 
```
#### Usage Tips
- The Finder application is accessible at:
```
/finder
```
- Layout    
The tool works best on a full-width page.  
It is recommended to remove sidebar blocks for this specific path.

- Emailing Results  
To allow users to email their results, install and configure the SMTP Authentication Support module.

- Caching  
REST endpoints are configured with no_cache options in finder.routing.yml to ensure seamless language switching between domains.

---

Requirements
Drupal: ^9.0 || ^10.0

PHP: ^8.0

Dependencies:
Paragraphs module