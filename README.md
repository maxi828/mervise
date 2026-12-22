# Mervise — Studio Website

Static, responsive, English-language studio website. No build dependencies.

## Local preview
Run `python3 -m http.server 8000 --directory public` from the repository root.

## Deploy on Netlify
Import this repository, set production branch to main, and leave the build command empty. The provided netlify.toml sets the publish directory to public. Configure the custom domain mervise.com in the Netlify domain dashboard, then use the DNS records Netlify provides at the domain registrar. Keep any existing MX or TXT records. The default Netlify project may require visitor access to be disabled before public launch.

## Content maintenance
- public/index.html — content and project details
- public/styles.css — responsive visual identity
- public/assets/ — concept illustrations and original vector mark
- Replace concept art with approved official gameplay screenshots before release.
- Establish a working business contact email before replacing the contact-section placeholder.
- Add the legal entity name and organization number once incorporation is complete.
- Confirm trademark clearance before public launch.
