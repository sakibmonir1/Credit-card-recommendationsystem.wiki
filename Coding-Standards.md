
# Coding Standards(Python)

## Naming Conventions: 
We shall use the standard naming conventions. Avoid using words like O, I, l. Package and modules names should all be lowercase

## Variable Name:
We will use a variable name in lower case. For multiple words, we'll use a variable in lower case with underscores

### Example:
name = 'recommender'
app_code  = "n6V78llT2352UUagDt295g"

## Constant Name:
We will use constants are on a module level and written in all capital letters with underscores separating words

### Example:
CARD_TYPE_CHOICES = (  
    ('card_type_Credit', 'Credit'),  
    ('card_type_Debit', 'Debit'),  
    ('card_type_Prepaid', 'Prepaid'),  
    )  

## Variable parenthesis:
We will avoid using unnecessary whitespace inside the parenthesis or brackets. 

### Example: 
We will use table(knives[2], {plate:2}) instead of using table( knives[ 2 ], { plate:1 } )

## Class names: 
The first word in the class name should be capitalized as it is the standard although pythons built-in classes are all in lowercase words

### Example:
class RecommendationAdmin(ImportExportModelAdmin):  
    pass

## Function and Method names:
We will use all lowercase words separated by underscores if necessary to improve readability. General conventions also follow the same standards

### Example:
    def get_queryset(self):
        return ProductQuerySet(self.model, using=self._db)

## Use of regular and updated comments are valuable to both the coders and users:
Comments should form complete sentences. If a comment is a full sentence, then the first word will be capitalized
