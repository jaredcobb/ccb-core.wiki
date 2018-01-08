## Overview

This is a good example of how to leverage the `ccb_core_after_insert_update_post` action in order to alter a newly inserted post. It also takes advantage of two classes that are available to you:

`CCB_Core_API` - A class that allows you to make `GET` requests to any CCB API service, and returns a standardized response that includes a serialized `SimpleXML` object.

`CCB_Core_Helpers` - A class that contains several helpful methods (in this case, a method that allows you to download and attach images from a CCB Amazon S3 CDN.

## Recipe

This code can exist in your theme's `functions.php` or your own plugin. **Be sure your API user is authorized to use the `event_profile` service in CCB.**

```php
/**
 * After an event is inserted / updated, get the event
 * image from CCB and attach it as a featured image.
 *
 * @param   SimpleXML $entity The entity object to be inserted / updated.
 * @param   array     $settings The current settings for the import.
 * @param   array     $args The args that will be used for wp_insert_post.
 * @param   string    $post_type The current post type.
 * @param   int       $post_id The new post id (or existing post id if update).
 */
function ccb_core_example_attach_event_images( $entity, $settings, $args, $post_type, $post_id ) {
	// Ensure we only run this code for events.
	if ( 'ccb_core_calendar' === $post_type ) {
		$event_id = false;

		// The event_id is stored as an attribute on the event_name node from CCB.
		// SimpleXML requires that we loop the attributes in order to get the values.
		foreach ( $entity->event_name->attributes() as $key => $value ) {
			$event_id = (int) $value;
			break;
		}

		// IMPORTANT: Recurring events in CCB are actually just a single event with
		// a calculated recurrence that is output to the public_calendar_listing service.
		// Therefore we are going to have multiple *instances* of each event and we
		// should not download an event's image multiple times. Instead, we can download
		// the image once (for the first occurrence) and save some post meta on it that
		// helps us attach it to all the following occurrences.
		$args = [
			'post_type' => 'attachment',
			'post_status' => 'inherit',
			'no_rows_found' => true,
			'fields' => 'ids',
			'meta_key' => 'ccb_core_entity_id',
			'meta_value_num' => $event_id,
		];

		// Run the query to see if we have already downloaded this image.
		$attachment_query = new WP_Query( $args );

		// If we already have this image, just attach it to this occurrence.
		if ( ! empty( $attachment_query->posts[0] ) ) {
			set_post_thumbnail( $post_id, $attachment_query->posts[0] );
		} else {
			// We didn't have the image, so prepare a new request to the CCB API.
			$api_args = [
				'id' => $event_id,
				'include_image_link' => true,
			];

			// We are calling the `event_profile` service because it allows us to get an event
			// image. Event images are not available on the `public_calendar_listing` service.
			$result = CCB_Core_API::instance()->get( 'event_profile', $api_args );

			// If we find an image, download and attach it to this post.
			if ( ! empty( $result['body']->response->events->event->image ) ) {
				// CCB_Core_Helpers is available to you in your theme / plugin. We
				// have a helper method called `download_image()` that will download
				// and attach an image to a post.
				$attachment_id = CCB_Core_Helpers::instance()->download_image(
					(string) $result['body']->response->events->event->image,
					"ccb_event_{$event_id}_image",
					$post_id
				);
				// If the download and attachment was successful, save some post meta on
				// this new image so that we can find it for all upcoming occurrences.
				if ( $attachment_id ) {
					update_post_meta( $attachment_id, 'ccb_core_entity_id', $event_id );
				}
			}
		}

	}
}

add_action( 'ccb_core_after_insert_update_post', 'ccb_core_example_attach_event_images', 10, 5 );
```