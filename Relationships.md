### Requires
* Domain: Recipe
* Codomain: Ingredient
* Arity: 2 (binary relationship)
* Cardinality: 1-to-many or many-to-many?
    * Consider recording the nutritional content of an ingredient
    * It will be easier to keep consistent if each "ingredient" is characterized once.
    * Assuming the nutritional details are consistent across recipes.
    * In that case, many-to-many is more appropriate

### Includes
* Domain: Recipe
* Codomain: Step
* Arity: 2
* Cardinality: many-to-many
    * Some steps will recur in many recipes.

### Has Quantity
* Scope note: The amount of a substance constituting an ingredient.
* Domain: Ingredient
* Codomain: Quantity
* Arity: 2
* Cardinality: many-1

### Has Constituent
* Scope note: the food substance constituting the ingredient
* Domain: Ingredient
* Codomain: Food substance
* Arity: 2
* Cardinality: many-1

### Directly follows
* Scope note: a temporal relationship between a step and the step that immediately follows it
* Domain: Step
* Codomain: Step
* Arity: 2
* Cardinality: 1-1

### Has Substep
* Scope note: A functional feature of an activity (per Winston, Chaffin, and Herrmann, 1987)
* Domain: Step
* Codomain: Step
* Arity: 2
* Cardinality 1-many

### Equal magnitude
* Scope note: equivalence relationship obtaining between quantities of equal magnitude
* Example: 1 US teaspoon equals 4.92892 ml
* Domain: Quantity
* Codomain: Quantity
* Arity: 2
* Cardinality: many-many

### Has source
* An attribution of the source of some recipe or other information.
* Domain: Recipe (may need a superclass later)
* Codomain: Source
* Arity: 2
* Cardinality: many-many
