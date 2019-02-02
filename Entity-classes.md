## All entities are understood to have titles and and descriptions expressed in text.

### Recipe
* A step-wise procedure for producing a quantity of food from a group of ingredients.
#### Recipe attributes
* Yield (Quantity).
* Number of servings (number)
* Serving size (quantity)
* Total time (temporal extent)
* Language

### Qualifying property 
* A property required for a quantity of a food substance in order to qualify for an ingredient
* Examples: "chopped," "sifted fine," "sautéd  to clear"
* Remark: Any ingredient may have more than one of these, so the only way this works as an attribute is conjunctively.
#### Attributes of a qualifying property
* Prerequisite (truth value). A prerequisite property is expected to obtain prior to the first step of the recipe through action by the cook (chopping, defrosting, etc.)
* Requirement (truth value). A requirement property distinguishes suitable from unsuitable food substances (fresh lemon juice as compared to bottled, kosher salt as compared to ordinary).

### Ingredient
A class of physical objects, each a quantity of a food substance
* Example: "1 bay leaf" is not a particular bay leaf, but whatever bay leaf is used during the execution of a particular recipe.
#### Ingredient attributes
* Optional (truth value).

### Quantity
A number with an optional unit of measurement, for example "2" or "2 teaspoons." A description of a magnitude.
Units of measurement are essential to the identity of what we'll call a quantity, so that "1 teaspoon" is a different quantity than "4.92892 cc" even though they are the same magnitude.
#### Quantity attributes
* Type: discrete vs. continuous

### Food Substance
A type of food or edible material that forms an ingredient or completed recipe. Examples include "potato," "salt," "cornstarch," and "chicken broth."


### Step
* A discrete ordered part of a repeatable process.
#### Example of a step
Place chicken and next 11 ingredients in a 6-qt. slow cooker. Cover and cook on LOW 6 hours or until chicken and vegetables are tender and chicken separates from bone.
#### Attributes of a step
* First in sequence (truth value)
* optional (truth value)

### Source
* A bibliographic description of an information resource
#### Attributes of a source
* Content (text)
* Notation (text)

### Tool
* A physical object that participates in a step or causes a qualifying property to obtain. Examples include "saucepan," "paring knife," "grater."
