# Removing Whitelist

## Problem

We have a whitelist in netgen, which is used to project standard library foreign functions into local programs, since they have a unique “STANDARD_LIB_LOC” location ID

## Solution

TForeign should only exist at the local level. We’ll change the ForeignDecl to include a list of participants that will be able to use the foreign function

Currently, to declare a foreign function in pirouette you would write:

Foreign print : string -> unit := “print”

What we want to add is

Foreign @A,B  print : string -> unit := “print”

Now print will be visible to participants A and B, and no one else. This will be an option, so if no target is specified, it will make the function usable for all participants.

## Affected areas of the compiler

**rename.ml** - Matching on a choreo statement. If we remove tforeign from choreo, then this can be safely removed since there won’t be choreo tforeign nodes to rename, although apparently if this is successful along with import, we won’t need renaming anymore at all

**Ast_locs.ml** - the tforeign case returns an empty set. Removing this should do nothing

**Ast_utils.ml**  - ast_choreo_type_info_map has a choreo TForeign case. Since this is generating type info from the ast, and choreo TForeign nodes won’t exist, this is fine to remove

**Dot_ast/Jsonify_ast/Pprint_ast** - There is both a local and choreo match case for tforeign. The local can stay, the choreo case should go since if we don’t have choreo tforeigns, there’s nothing to generate

**Netgen** - Here choreo statements are being projected into net ir. The tforeign match case just goes from choreo to net, since neither should exist, we can remove freely

**Typ_infer** - We can remove the choreo match case for TForeign since we no longer have choreo TForeign nodes

**In all match cases of ForeignDecl, we’ll have to add in our extra parameter**

## Replacing Choreo and Net TForeign with participant list

To the choreo ForeignDecl type, I would add an optional string list, which contains the names of endpoints.
In the parser, I would change the foreigndecl case to include that list. I’ll have to figure out how options work in a parser, and assign some default “ALL” value if no argument is given.

We don’t need the list in the net ForeignDecl because after projection we’re in a local program, so they shouldn’t know about the other participants in the program

I will add an ast_util which will go before collect_ffi_info which will look at each foreign_decl, and see if it has “ALL” as its participant list. If so, replace it with the list of all locations (which is known to us at this point). It will also check if the given participants exist, using the list of all locations

In netgen, before we do choreo_type_epp on a foreigndecl, we check if the target location is in the participant list, and if it is, we call epp_choreo_type attaching that loc_id to the choreo type, that way it will be projected into net. Otherwise, it will call epp_choreo_type as already implemented which will return Unit

**When this is done, we can delete the white list and the check for the white list, and types will be projected correctly**

## Current Progress

-There are tests for projecting types and the ast_util which validates the list \
-The ast_util is implemented and passes testing, which means participant lists are being sanitized correctly and we can handle the ALL participant list and lists with invalid participants \
-The parser still needs to be updated to handle the participant list \
-Netgen still needs to be updated to project types

