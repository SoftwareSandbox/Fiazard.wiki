# Choosing a dropwizard module
At first sight there are two OSS projects I found.
There's [https://github.com/commercehub-oss/dropwizard-mongo](CommerceHub OSS's version) and there's [https://github.com/eeb/dropwizard-mongo](eeb's version).

## CommerceHub OSS's
CommerceHub seems to have better support, nicer/cleaner documentation and seems to be more active (3 people supporting CommerceHub, main contributor to dropwizard-mongo `mhorne` is generally more active on github than `eeb`.)

They also have a proper release plan which delivers an pluggable gradle dependency.

This repo is also featured on dropwizard's [http://modules.dropwizard.io/thirdparty/](3rd party module page).

## Eeb's
Eeb's repository has more stars, and a way to configure multiple connections (something that CommerceHub might also have but haven't looked into yet).

This one also comes with HealthChecks.

This repo is not very much supported and according to the contributor himself, is very new, but then hasn't committed anything in 6 months.