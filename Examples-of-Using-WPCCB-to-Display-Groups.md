How exactly do you get access to the posts or fields associated with a specific group?

## Display Group Name
    get_the_title();

## Display Group Description
    get_the_content();

## Display Group Image
    if ( has_post_thumbnail() ) {
        the_post_thumbnail();
    }

## Display Day of Week
    $term_list = wp_get_post_terms( get_the_ID(), 'group_days' );
    foreach ( $term_list as $term_single ) {
        echo $term_single->name;
    }

## Display Time of Day
    $times_list = wp_get_post_terms( get_the_ID(), 'group_times' );
    foreach ( $times_list as $time_single) {
        echo $time_single->name;
    }

## Display Group Type
    $type_list = wp_get_post_terms( get_the_ID(), 'group_types' );
    foreach ( $types_list as $type_single) {
        echo $type_single->name;
    }