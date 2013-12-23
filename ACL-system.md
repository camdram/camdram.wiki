The key feature of the ACL system is that the controllers do not have to contain logic of who can add/edit/delete/view what - it's all handled elsewhere. I.e. in a controller one can go:

   $this->get('camdram.security.acl.helper')->isGranted('EDIT', $entity)

which will return true or false based on the user that is currently logged in. A separate system is responsible for working out whether the currently logged in user has the ability to process the given entity.

# ACL helper functions

The ACL helper has two functions which can be queried:

`$this->get('camdram.security.acl.helper')->isGranted('EDIT', $entity)`, which just returns true/false

`$this->get('camdram.security.acl.helper')->ensureGranted('EDIT', $entity)`, which either does nothing or throws an AuthenticationException, which causes Symfony to either redirect to the login page (if no user is logged in), or output a 403 'Access Denied' page.

The first parameter is one of 'VIEW', 'EDIT', 'CREATE', 'DELETE', 'APPROVE'. NB the 'CREATE' permission allows the user to create an entity, but not necessarily to make it public. In order for the entity to become live, it must be moderated by someone with the 'APPROVE' permission for the entity. The idea is that if someone who creates a show has the 'APPROVE' permission it is automatically approved, otherwise it must not be made public initially.

The second parameter is any entity (e.g. show, venue, user, society etc). The exception is for the 'CREATE' permission, which is not specific to any particular entity; instead the fully qualified class name should be passed as the second argument, e.g. 'Acts\\CamdramBundle\\Entity\\Show'.

Additionally, there is a Twig function, `is_granted`, which can be used to make ACL queries in templates. E.g.:

   `{% if is_granted('DELETE', show) %}<a href="#">Delete this show</a>{% endif %}`

# Evaluating ACL requests

The above calls get routed to Symfony's ACL system, which use a series of 'voters' defined in [src/Acts/CamdramSecurityBundle/Security/Acl/Voter](https://github.com/camdram/camdram/tree/master/src/Acts/CamdramSecurityBundle/Security/Acl/Voter). Access is only granted if the user is logged in, at least one voter returns 'ACCESS_GRANTED', and zero voters return 'ACCESS_DENIED'. The voters are fairly self-explanatory, but a few examples are:

 * the AdminVoter, which allows an admin to perform any task
 * the ShowVoter, which allows society and venue admins to edit and approve their shows
 * the OwnerVoter, which allows people who 'own' entities (as defined by the access control table(s) in the database) to edit them.
