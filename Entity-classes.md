### Recipe
* The major focus of a recipe record is, of course the recipe.
* What kind of thing is a recipe?
    * An abstract procedure, or sequence of steps?
    * A description of that abstract procedure?
    * For example, if I translate the English description of the chicken soup recipe into Esperanto, is it
      the same recipe or a different recipe? Yes, if it's a procedure, no if it's a description.
#### Recipe attributes
* Yield (Codomain: Quantity).
* Number of servings (codomain: number)
* Serving size (Codomain: quantity)
* Total time (temporal extent)
* Title (Text)

### Ingredient
* Example: "1 bay leaf"
* That "1 bay leaf" is not really a physical thing.
* What if "1 bay leaf" appears in more than one recipe. Is that the same ingredient or a different ingredient?
* Seems to include a quantity or amount
* Actually seems to be a class of things: each single bay leaf, for example.
#### Ingredient attributes
* Qualifying property (codomain: property; examples: "chopped," "sautéd  to clear"
* Optional vs. Required
* Description (Text)

### Quantity
* A number with an optional unit of measurement, for example "2" or "2 teaspoons"
* Units of measurement are essential to the identity of what we'll call a quantity, so that "1 teaspoon" is a different quantity than "4.92892 cc" even though they are the same magnitude. So quantities are descriptions of magnitudes.
#### Quantity attributes
* Discrete vs. continuous

### Food Substance
* A type of food or edible material that forms an ingredient or completed recipe
* Example: potato, salt, cornstarch, chicken broth
#### Food substance attributes
* Description (text)

### Step
* A description of a part of a repeatable process.
#### Example of a step
Place chicken and next 11 ingredients in a 6-qt. slow cooker. Cover and cook on LOW 6 hours or until chicken and vegetables are tender and chicken separates from bone.
#### Attributes of a step
* First in sequence (codomain: truth value)
* Required (codomain: truth value)

### Source
* A bibliographic description of an information resource
#### Attributes of a source
* Content (text)
* Notation (text)
