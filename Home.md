## Quick Start Guide

### Target Audience
---
This wiki is geared towards developers who wish to extend and customize the plugin. For general usage information visit [https://www.wpccb.com/documentation/](https://www.wpccb.com/documentation/)

### Why CCB Core?
---
CCB Core is intended to be a plugin _for developers_ that provides a framework for synchronizing Church Community Builder API data into WordPress.

### Customize & Extend
---
Out of the box, CCB Core provides a basic integration with the `group_profiles` and `public_calendar_listing` services. It uses a [Synchronizer](Synchronizer.md) in order to import [CCB Entities](CCB-Entities.md) as [Custom Post Types](Custom-Post-Types.md), [Custom Taxonomies](Custom-Taxonomies.md), and Post Meta.

There are **three** main ways to customize or extend (build upon) this plugin.

#### Actions & Filters
The plugin [exposes several hooks](Hooks.md) that will allow you to customize many of the default settings & fire your own code during the synchronization process. Using these hooks you can alter most of the tasks performed by the plugin. Need a hook? [Create an issue](https://github.com/jaredcobb/ccb-core/issues) and let's discuss the best implementation!

#### Custom Post Type Classes
A [Custom Post Type Class](Custom-Post-Types.md) is at the heart of how we map a [CCB Entity](CCB-Entities.md) to a Custom Post in WordPress.

Think of it like this: A "thing" in CCB (like a Group) becomes a "thing" in WordPress (a single post of a _type_ called `ccb_core_group`).

#### Custom Taxonomy Classes
A [Custom Taxonomy Class](Custom-Taxonomies.md) is how we map some of the properties _of_ a [CCB Entity](CCB-Entities.md) to a Custom Taxonomy in WordPress. These custom taxonomies must always link (relate to) a Custom Post Type.

For example, a Group may belong to a Group Type in the same way a Post belongs to a Category. 

### Recipes
---
There are [a few code samples](Recipes.md) that demonstrate how to customize the plugin and create your own Custom Post Type Classes that map to other CCB API services.

Have you created something that may be useful for others to see? The Wiki is open, please add your example!