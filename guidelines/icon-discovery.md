# Icon discovery

Read this before using any icon. Never guess an icon name: verify it exists first.

## The icon set

- `sds-futu` ships **287 icons** as React components. The set follows **Feather** icons, so names are Feather names in PascalCase with an `Icon` prefix: `log-out` → `IconLogOut`, `alert-triangle` → `IconAlertTriangle`.
- Figma's SDS file has many more icon components than the package. An icon that exists in Figma may not exist in code. Only the package counts.

## How to use an icon

```tsx
import { IconLogOut } from "sds-futu";

<IconLogOut size="20" />
```

- Import from `sds-futu` only. No sub-paths, no `lucide-react`, no inline SVGs.
- Use the component directly with a `size` prop. Never wrap it in `<Icon>`.
- Check the `size` prop's type in the icon's `.d.ts` for the allowed values. Default to `"20"` next to body text and `"24"` on its own.
- Don't hard-code an icon's colour. Let it follow the surrounding component. If it needs a different colour, set it on the parent with a `var(--sds-*)` token.

## How to find an icon

1. **Think of the Feather name.** Use the table below for common needs.
2. **Verify it exists** in the installed package:

   ```sh
   ls node_modules/sds-futu/dist/lib/ui/icons/ | grep -i "logout"
   ```

   or search the type declarations:

   ```sh
   grep -rhoE "Icon[A-Z][A-Za-z0-9]*" node_modules/sds-futu/dist/lib/ui/icons/ | sort -u | grep -i "alert"
   ```
3. **Search by meaning, not just the exact word.** Try synonyms: `close` / `x`, `delete` / `trash`, `settings` / `sliders`.
4. **If nothing fits,** pick the closest verified icon and add a comment: `// SDS gap: no <what> icon, used <IconName>`.

## Common needs (verify before use)

| Need | Feather icon |
|---|---|
| Close, dismiss, clear | `IconX` |
| Confirm, done | `IconCheck` |
| Menu (hamburger) | `IconMenu` |
| Search | `IconSearch` |
| Add | `IconPlus` |
| Remove | `IconMinus` |
| Delete | `IconTrash` / `IconTrash2` |
| Edit | `IconEdit` / `IconEdit2` / `IconEdit3` |
| Settings | `IconSettings` |
| Email | `IconMail` |
| Password, secure | `IconLock` |
| Show / hide password | `IconEye` / `IconEyeOff` |
| User, profile | `IconUser` |
| Sign out | `IconLogOut` |
| Sign in | `IconLogIn` |
| Home | `IconHome` |
| Notifications | `IconBell` |
| Calendar, date | `IconCalendar` |
| Next / previous | `IconChevronRight` / `IconChevronLeft` |
| Expand / collapse | `IconChevronDown` / `IconChevronUp` |
| Go to, forward | `IconArrowRight` |
| External link | `IconExternalLink` |
| Download / upload | `IconDownload` / `IconUpload` |
| Filter | `IconFilter` |
| Info | `IconInfo` |
| Warning | `IconAlertTriangle` |
| Error | `IconAlertCircle` |
| Success | `IconCheckCircle` |
| Social | `IconTwitter`, `IconInstagram`, `IconYoutube`, `IconLinkedin` |

## Icon-only controls

- Use `IconButton`, not a `Button` with only an icon inside.
- Always give it an `aria-label` describing the action ("Close dialog", not "X").
- For a row of social links use `SocialButtons`, not hand-built icon buttons.
