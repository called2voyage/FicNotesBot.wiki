# FicNotesBot

**FicNotesBot** allows a user to track notes related to stories they are writing without leaving Discord.

## Prerequisites

 * Python 3.5+
 * discord.py 1.4.1+
 * Django 3.1.2+
 * python-dotenv 0.14.0+

## Summary

FicNotesBot was intended to be used with The Ficiverse server on Discord, associated with the [Ficiverse](https://old.reddit.com/r/Ficiverse/wiki/welcome) network of subreddits, but it should be compatible with other servers as well. It has a few commands that should be relatively simple to use with knowledge of the syntax:

`!ficnotesbot add story [name]` - Adds a story with the given name to the user's log

`!ficnotesbot add [story_element_type] [name] > [story]` - Adds a story element (character, object, event, place, concept) with the given name to the given story

`!ficnotesbot add plotpoint "[index]" [header] > [story]` - Adds a plot point with the given index (such as "1.1") to the given story, and also stores a header that briefly describes the plot point

`!ficnotesbot add note [note_text] > [element] > [story]` - Adds a note (using the given text) to a story element or plot point by given name/index, in the given story

`!ficnotesbot list stories` - Lists all the user's stories

`!ficnotesbot list [story_element_type] in [story]` - Lists all the story elements of the given type (characters, objects, events, places, concepts) in the given story

`!ficnotesbot list plotpoints in [story]` - Lists all the plot points in the given story

`!ficnotesbot list notes for [element] > [story]` - Lists all the notes for a given element in a given story

The bot should soon be expanded with additional commands for updating/removing items.

It uses Django to store the user's notes in a server-side sqlite database. Django provides a convenient way for encoding the data models, and the flexibility to expand the feature set to include many ways of processing and retrieving the data.

A *.env* file with the necessary Discord bot configuration should be placed in the base directory with **run.sh** and **manage.py**. A *secret* file containing the Django secret key should also be placed in the base directory.

This manual assumes you have access to the FicNotesBot app configuration and the appropriate privileges on a Discord server, or that you know how to configure your own. If you do not know how to set this up, consult Discord's [Developer docs](https://discord.com/developers/docs/intro).