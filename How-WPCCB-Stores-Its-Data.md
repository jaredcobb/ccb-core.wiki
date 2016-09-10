## In Posts
The custom post types are kept are in the posts database table. You can show only those CPTS that are part of WPCCB by performing the following SQL query:

    SELECT * FROM posts WHERE post_type='ccb-core-groups'

## In Taxonomies
The taxonomies are stored in the term_taxonomy table. The relevant taxonomies are:
  1. group_days
  1. group_types
  1. group_times
  1. group_departments
  1. group_tags

## In Post Meta
The custom fields associated with the Groups Custom Post Type in WPCCB are stored in the postmeta database table as follows:
  1. leader_full_name
  1. leader_email
  1. group_calendar_feed
  1. longitude
  1. latitude
  1. address_line_1
  1. address_line_2