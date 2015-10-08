 *namespace: WPKit\Taxonomy*  

Wrapper class for [register_taxonomy](https://codex.wordpress.org/Function_Reference/register_taxonomy).   
Register and configure a taxonomy.  

## Constructor
string $slug - unique key;    
string $singular_name - taxonomy title (singular);   
array $labels (optional) - [array](http://codex.wordpress.org/Function_Reference/register_taxonomy#Arguments) of taxonomy labels;   

Example:
```php
$brand_taxonomy = new Taxonomy( 'brand', __( 'Brand' ) );  
```
This example creates a taxonomy named "Brand".   

## Methods:  

#### add_post_type( $post_type )
Attach [[Post Type|PostType]] to taxonomy.

#### add_custom_field( $key, $title, $field = null )
Add [TaxonomyField] to taxonomy.

Example:
```php
$brand_taxonomy->add_custom_field( 'logo', __('Logo'), 'Image' );  
// get the filed value  
$value = Taxonomy::get_custom_field_value( $term_id, 'logo' );  

// equivalent 
$brand_logo = new TaxonomyField( 'brand', 'logo', __('Logo'), 'Image' );  
$value = TaxonomyField::get( $term_id, 'logo' );  
```

### set_pluralize( $pluralize )
Set automatic pluralization.      
Default: true  


### set_display_in_table( $is_display )
Данный метод указывает будет ли отображаться таксономия в таблице листига post type.      
Default: true
