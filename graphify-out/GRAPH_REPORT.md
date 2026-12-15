# Graph Report - landing-swordvoice-2.0  (2026-12-14)

## Corpus Check
- 441 files · ~155,572 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 7 file(s) not represented in the graph (top: (none) 3, .example 1, .ico 1)

## Summary
- 1739 nodes · 4248 edges · 102 communities (89 shown, 13 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 137 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Env & OAuth PKCE
- Route Test Tooling
- Social Icons
- Admin Guard & Roles
- Auth Pages & OAuth Callback
- Login Form
- Paths Plan & API Layer
- Not-Found & Routes
- Token Refresh
- Contact Flow
- Home Sections & Motion
- Notifications & Admin Messages
- Registro y Correo Plan
- React Query & Providers
- Profile Form
- Form Inputs
- API Errors & Mentor Query
- Learning Paths Data
- Agents & Project Rules
- Path Progress & Schemas
- Admin Path Roles
- Perfil y Foto Plan
- Profile Schema & Upload
- Error Pages
- Basic Icons
- Mobile Menu
- Dependencies & Build Config
- App Router Rules Plan
- ESLint Config
- Dev Dependencies
- API Client
- Dashboard Nav
- Register Form
- Dashboard Pages
- Route Layouts
- Paths Index & Envelope
- TypeScript Config
- Clean Export Script
- Mentores Landing Plan
- Auth Schema
- Path Detail UI
- Account Block & Chevron
- Path Icons
- Test Dependencies
- SEO Robots & Sitemap
- Mentor Landing Form
- Feature Architecture
- Admin Users Route
- Sword & Crown Icons
- Navbar
- Legal Document UI
- Image Resize
- Dashboard Path Page
- User Search Form
- Features Roadmap
- Profile Page
- Path Card
- Home Layout
- Marketing Layout & Footer
- Users Table
- Certification UI
- Avatar
- User Panel Tests
- Profile Photo
- OAuth Design
- NPM Scripts
- Password Recovery
- Privacy & Terms
- Users Admin URL Tests
- API Rules & Paths Design
- Users Admin URL Params
- Logos
- User Panel
- Haiku Agents Plan
- Hero Section
- Product Views Plan
- Dashboard Slots
- Server Env
- Vite Test Config
- Home Background Image
- About Background Image
- Root Layout
- Contact Form UI
- Dashboard Menu Tests
- Contact Background Image
- Our SwordVoices Background
- Tailwind Config
- Paths Background Image
- Profile Query Tests
- Profile Form Schema Tests
- Legal Feature
- Next Config
- Guest Route Group
- ESLint TS Resolver
- jsdom
- Node Types
- Services Background Image
- README

## God Nodes (most connected - your core abstractions)
1. `vitest` - 109 edges
2. `react` - 83 edges
3. `@testing-library/react` - 76 edges
4. `apiClient` - 60 edges
5. `ApiError` - 54 edges
6. `@tanstack/react-query` - 52 edges
7. `next` - 52 edges
8. `notifyError()` - 49 edges
9. `routes` - 44 edges
10. `isApiErrorCode()` - 38 edges

## Surprising Connections (you probably didn't know these)
- `Swordvoices cards preview HTML` --conceptually_related_to--> `Mentores en la landing design`  [INFERRED]
  swordvoices-cards-preview.html → docs/superpowers/specs/2026-10-21-mentores-en-landing-design.md
- `renderRoute()` --calls--> `renderWithClient()`  [EXTRACTED]
  src/app/(auth)/verify-email/page.test.tsx → test/renderWithClient.tsx
- `lastNotifiedMessage()` --indirect_call--> `notifyError()`  [INFERRED]
  src/features/profile/hooks/useChangePhotoMutation.test.ts → src/common/errors/notifyError.ts
- `Agent orchestration flow` --references--> `Developer subagent`  [EXTRACTED]
  CLAUDE.md → .claude/agents/developer.md
- `Feature 1-B mentors on landing` --conceptually_related_to--> `Mentores en la landing design`  [INFERRED]
  docs/roadmap/features.md → docs/superpowers/specs/2026-10-21-mentores-en-landing-design.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Agent orchestration cycle** — claude, claude_flujo_con_agentes, claude_agents_developer, claude_agents_tester, docs_architecture_conventions [EXTRACTED 1.00]
- **Integration sub-projects chain rooted at real session** — docs_superpowers_specs_2026_10_19_sesion_real_design, docs_superpowers_specs_2026_10_19_registro_y_correo_design, docs_superpowers_specs_2026_10_19_oauth_design, docs_superpowers_specs_2026_10_19_perfil_y_foto_design, docs_superpowers_specs_2026_10_19_admin_y_paneles_design [INFERRED 0.85]
- **Auth token storage and refresh flow** — docs_superpowers_specs_2026_10_19_sesion_real_design_token_storage, docs_superpowers_specs_2026_10_19_sesion_real_design_refresh_rotation, docs_superpowers_specs_2026_10_19_oauth_design_pkce_flow, docs_superpowers_specs_2026_10_19_registro_y_correo_design_email_verification [INFERRED 0.75]
- **Contact flow end-to-end chain** — docs_superpowers_plans_2026_10_14_haiku_agents_conventions_contact_schema, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_contact_form, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_use_contact_form, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_use_send_contact_email, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_contact_service, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_http_request, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_send_email_route, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_deliver_contact_email, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_get_server_env [EXTRACTED 1.00]
- **Agent orchestration workflow (conventions, developer, tester, CLAUDE.md)** — docs_architecture_conventions, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_developer_agent, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_tester_agent, claude_md, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_task8_conventions_agents [EXTRACTED 1.00]
- **Architecture boundary enforcement** — docs_superpowers_plans_2026_10_14_haiku_agents_conventions_eslint_boundaries, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_screaming_folder_architecture, docs_superpowers_plans_2026_10_14_haiku_agents_conventions_task7_eslint, docs_architecture_conventions [INFERRED 0.85]
- **Auth flow: sesión local, guard y formularios** — docs_superpowers_plans_2026_10_14_vistas_de_producto_session_store, docs_superpowers_plans_2026_10_14_vistas_de_producto_session_guard, docs_superpowers_plans_2026_10_14_vistas_de_producto_login_page, docs_superpowers_plans_2026_10_14_vistas_de_producto_register_page, docs_superpowers_plans_2026_10_14_vistas_de_producto_recover_password_page [EXTRACTED 1.00]
- **Registration and verification email flow** — docs_superpowers_plans_2026_10_19_registro_y_correo_useregistermutation, docs_superpowers_plans_2026_10_19_registro_y_correo_useresendverificationmutation, docs_superpowers_plans_2026_10_19_registro_y_correo_useregisterform, docs_superpowers_plans_2026_10_19_registro_y_correo_registeremailsent [INFERRED 0.85]
- **Password reset flow** — docs_superpowers_plans_2026_10_19_registro_y_correo_useforgotpasswordmutation, docs_superpowers_plans_2026_10_19_registro_y_correo_userecoverpasswordform, docs_superpowers_plans_2026_10_19_registro_y_correo_useresetpasswordmutation, docs_superpowers_plans_2026_10_19_registro_y_correo_useresetpasswordform, docs_superpowers_plans_2026_10_19_registro_y_correo_resetpassword [INFERRED 0.85]
- **Unverified login and resend flow** — docs_superpowers_plans_2026_10_19_registro_y_correo_useloginmutation, docs_superpowers_plans_2026_10_19_registro_y_correo_useloginform, docs_superpowers_plans_2026_10_19_registro_y_correo_unverifiedemailnotice, docs_superpowers_plans_2026_10_19_registro_y_correo_useresendverificationmutation [INFERRED 0.85]
- **Paths data flow (schema to query to UI)** — docs_superpowers_plans_2026_10_15_paths_path_schemas, docs_superpowers_plans_2026_10_15_paths_path_query_options, docs_superpowers_plans_2026_10_15_paths_build_trail, docs_superpowers_plans_2026_10_15_paths_paths_section [EXTRACTED 0.75]
- **OAuth sign-in flow (start, provider, callback, exchange)** — docs_superpowers_plans_2026_10_19_oauth_start_hook, docs_superpowers_plans_2026_10_19_oauth_authorize_url, docs_superpowers_plans_2026_10_19_oauth_callback_hook, docs_superpowers_plans_2026_10_19_oauth_sign_in_mutation, docs_superpowers_plans_2026_10_19_oauth_attempt_storage [EXTRACTED 0.85]
- **Flujo de datos admin con cache de TanStack Query** — docs_superpowers_plans_2026_10_19_admin_y_paneles_use_users_query, docs_superpowers_plans_2026_10_19_admin_y_paneles_use_user_query, docs_superpowers_plans_2026_10_19_admin_y_paneles_assign_mutation, docs_superpowers_plans_2026_10_19_admin_y_paneles_remove_mutation, docs_superpowers_plans_2026_10_19_admin_y_paneles_pathrolecache [INFERRED 0.75]
- **Composicion de rutas segun conventions 4.8** — docs_superpowers_plans_2026_10_14_nextjs_app_router_rules_rat_layout_marco, docs_superpowers_plans_2026_10_14_nextjs_app_router_rules_rat_page_compone, docs_superpowers_plans_2026_10_14_nextjs_app_router_rules_section_4_8, src_app_app_dashboard_admin_layout, src_app_app_dashboard_admin_users_page [INFERRED 0.75]
- **Auth session flow (token storage, refresh, guard)** — docs_superpowers_plans_2026_10_19_sesion_real_token_storage, docs_superpowers_plans_2026_10_19_sesion_real_use_session, docs_superpowers_plans_2026_10_19_sesion_real_refresh_session, docs_superpowers_plans_2026_10_19_sesion_real_api_client_interceptors, docs_superpowers_plans_2026_10_19_sesion_real_use_session_guard [INFERRED 0.75]
- **Profile photo upload flow (resize, signed PUT, confirm)** — docs_superpowers_plans_2026_10_19_perfil_y_foto_resize_image, docs_superpowers_plans_2026_10_19_perfil_y_foto_upload_to_signed_url, docs_superpowers_plans_2026_10_19_perfil_y_foto_change_photo_mutation [EXTRACTED 1.00]
- **Developer workstation composition** — public_backgrounds_homebackground_code_monitors, public_backgrounds_homebackground_tablet_code_view, public_backgrounds_homebackground_sensor_alarm_flowchart, public_backgrounds_homebackground_ambient_neon_lighting [INFERRED 0.75]
- **Developer workspace scene (coding, planning, hardware)** — public_backgrounds_ourswordvoicesbackground_developer_at_desk, public_backgrounds_ourswordvoicesbackground_code_editor_screens, public_backgrounds_ourswordvoicesbackground_flowchart_sketch [INFERRED 0.75]

## Communities (102 total, 13 thin omitted)

### Community 0 - "Env & OAuth PKCE"
Cohesion: 0.05
Nodes (42): RFC-7636, optionalClientId, publicEnv, publicEnvSchema, assign, providers, state, iconPaths (+34 more)

### Community 1 - "Route Test Tooling"
Cohesion: 0.07
Nodes (27): @testing-library/react, @testing-library/user-event, vitest, renderRoute(), router, SearchParams, renderRoute(), router (+19 more)

### Community 2 - "Social Icons"
Cohesion: 0.06
Nodes (33): FolderIcon(), GithubIcon(), LinkedinIcon(), UserBadgeIcon(), UserCircleIcon(), UserInComputer(), UsersIcon(), WorldIcon() (+25 more)

### Community 3 - "Admin Guard & Roles"
Cohesion: 0.06
Nodes (36): AdminGuard, /auth/me (useMeQuery), DashboardSlots oculto sin roles, Entrada Usuarios en dashboardNav, readUsersAdminParams, routes.DASHBOARD_ADMIN y DASHBOARD_ADMIN_USERS, useAdminAccess, useCurrentUser (primaryRole, isAdmin, hasPathRoles) (+28 more)

### Community 4 - "Auth Pages & OAuth Callback"
Cohesion: 0.08
Nodes (35): metadata, OAuthCallbackRoute(), OAuthCallbackRouteProps, LoginPage(), metadata, metadata, RegisterPage(), metadata (+27 more)

### Community 5 - "Login Form"
Cohesion: 0.07
Nodes (27): @hookform/resolvers, react-hook-form, zod, defaultValues, useLoginForm(), login(), setup(), useLoginMutation() (+19 more)

### Community 6 - "Paths Plan & API Layer"
Cohesion: 0.07
Nodes (35): Paths Implementation Plan, apiClient (single axios instance), ApiError with errorCode, Global axios HTTP layer, buildMockProgress (temporary progress), buildTrail, /dashboard/paths/[slug] route, Path detail components (+27 more)

### Community 7 - "Not-Found & Routes"
Cohesion: 0.14
Nodes (16): NotFound(), ButtonLink(), ButtonLinkProps, routes, AuthStatus(), AuthStatusProps, AuthTextButton(), AuthTextButtonProps (+8 more)

### Community 8 - "Token Refresh"
Cohesion: 0.12
Nodes (22): AuthTokens, REFRESH_LOCK_NAME, refreshSession(), RequestTokens, rotate(), rotated, withLock(), clearTokens() (+14 more)

### Community 9 - "Contact Flow"
Cohesion: 0.09
Nodes (28): ApiError class, BackToTopButton organism, buildContactEmailHtml, ContactForm organism, contactSchema zod object, sendContactEmail in contactService, deliverContactEmail server function, escapeHtml (+20 more)

### Community 10 - "Home Sections & Motion"
Cohesion: 0.15
Nodes (20): framer-motion, HomePage(), Typography(), AboutSection(), BackToTopButton(), ContactSection(), HeroSection(), SectionDivider() (+12 more)

### Community 11 - "Notifications & Admin Messages"
Cohesion: 0.13
Nodes (17): react-hot-toast, notifyError(), adminMessages, landing, setup(), updateMentorLanding(), UpdateMentorLandingRequest, useUpdateMentorLandingMutation() (+9 more)

### Community 12 - "Registro y Correo Plan"
Cohesion: 0.10
Nodes (26): Registro y correo implementation plan, apiClient, authMessages, AuthStatus, AuthTextButton, isApiErrorCode, notifyError, readToken (+18 more)

### Community 13 - "React Query & Providers"
Cohesion: 0.12
Nodes (19): @tanstack/react-query, createQueryClient(), shouldRetry(), assignPathRole(), AssignPathRoleRequest, setup(), user, useAssignPathRoleMutation() (+11 more)

### Community 14 - "Profile Form"
Cohesion: 0.12
Nodes (19): optional, Profile, ProfileForm(), ProfileFormProps, useProfileForm(), setup(), updateProfile(), useUpdateProfileMutation() (+11 more)

### Community 15 - "Form Inputs"
Cohesion: 0.11
Nodes (19): Checkbox(), CheckboxProps, InputController(), InputControllerProps, MultilineHarness(), Values, Input(), InputProps (+11 more)

### Community 16 - "API Errors & Mentor Query"
Cohesion: 0.12
Nodes (13): apiClient, authTokensSchema, isApiErrorCode(), landing, getUser(), user, useUserQuery(), credentials (+5 more)

### Community 17 - "Learning Paths Data"
Cohesion: 0.11
Nodes (17): LEARNING_PATH_IDS, LearningPath, LearningPathId, learningPaths, RankRow(), RankRowProps, currentUser, myPath (+9 more)

### Community 18 - "Agents & Project Rules"
Cohesion: 0.15
Nodes (25): CLAUDE.md project instructions, Developer subagent, Developer prohibited actions, Developer final report format, Tester subagent, Tester test process, Agent orchestration flow, CLAUDE.md project instructions (+17 more)

### Community 19 - "Path Progress & Schemas"
Cohesion: 0.11
Nodes (22): usePathProgress(), certificationProviderSchema, PathDetail, pathDetailSchema, PathProgress, pathProgressSchema, requiredCertificationSchema, Subtopic (+14 more)

### Community 20 - "Admin Path Roles"
Cohesion: 0.10
Nodes (19): adminMessages, GET /users (paginado, limit 20), PUT y DELETE /users/{id}/path-roles/{pathId}, useAssignPathRoleMutation, pathRoleLabels y PathRoleType, PathRoleRow, pathRoleCache (applyUpdatedUser, handlePathRoleError), pathSummarySchema en common/api (+11 more)

### Community 21 - "Perfil y Foto Plan"
Cohesion: 0.11
Nodes (20): Perfil y foto implementation plan, Avatar component, useChangePhotoMutation, getInitials (moved to common/utils), Profile form, resizeImage (canvas resize to 512px WebP), toProfilePatch, uploadToSignedUrl (+12 more)

### Community 22 - "Profile Schema & Upload"
Cohesion: 0.14
Nodes (17): profileSchema, valid, SIGNED_UPLOAD_FAILED, blob, uploadToSignedUrl(), GENERIC_ERROR_MESSAGE, NETWORK_ERROR_MESSAGE, SESSION_EXPIRED_MESSAGE (+9 more)

### Community 23 - "Error Pages"
Cohesion: 0.13
Nodes (14): Archivos especiales solo cuando aportan, ErrorPage(), ErrorPageProps, GlobalError(), GlobalErrorProps, Button(), ButtonProps, MentorLandingForm() (+6 more)

### Community 24 - "Basic Icons"
Cohesion: 0.15
Nodes (16): CheckIcon(), IProps, ExternalLinkIcon(), IProps, IProps, SwordsIcon(), STATUS_LABEL, TopicStep() (+8 more)

### Community 25 - "Mobile Menu"
Cohesion: 0.14
Nodes (10): Hamburguer(), MobileMenu(), MobileMenuProps, items, renderMenu(), getLabelColor(), MobileMenuLink(), MobileMenuLinkProps (+2 more)

### Community 26 - "Dependencies & Build Config"
Cohesion: 0.09
Nodes (21): dependencies, axios@^1.20.0, framer-motion@^11.18.2, @hookform/resolvers@^5.9.1, next@15.5.27, @opennextjs/cloudflare@^1.20.11, react@^19.3.0, react-dom@^19.3.0 (+13 more)

### Community 27 - "App Router Rules Plan"
Cohesion: 0.16
Nodes (15): Plan: Reglas de App Router de Next.js, Paginas auth componen AuthIntro, AuthCard y formulario, CLAUDE.md, .claude/rules/nextjs-app-router.md, Layout del dashboard sin navbar publico, .claude/agents/developer.md (checklist 4.8), .eslintrc.json overrides de 4.8, Landing compuesta en (marketing)/(home)/page.tsx (+7 more)

### Community 28 - "ESLint Config"
Cohesion: 0.10
Nodes (19): extends, typescript, overrides, plugins, root, rules, boundaries/element-types, boundaries/entry-point (+11 more)

### Community 29 - "Dev Dependencies"
Cohesion: 0.10
Nodes (20): devDependencies, autoprefixer@^10.0.1, eslint@^8, eslint-config-next@15.5.27, postcss@^8, prettier@3.1.1, @testing-library/react@^16.3.3, @testing-library/user-event@^14.6.8 (+12 more)

### Community 30 - "API Client"
Cohesion: 0.13
Nodes (12): axios, AxiosRequestConfig, NO_REFRESH_URLS, readBearer(), readString(), requestTokens(), retryAfterRefresh(), newPair (+4 more)

### Community 31 - "Dashboard Nav"
Cohesion: 0.19
Nodes (10): next, SidebarNavItem(), SidebarNavItemProps, dashboardNav, DashboardNavItem, ids(), user, visibleItems() (+2 more)

### Community 32 - "Register Form"
Cohesion: 0.18
Nodes (10): react, authMessages, defaultValues, useRegisterForm(), register(), RegisterRequest, body, useRegisterMutation() (+2 more)

### Community 33 - "Dashboard Pages"
Cohesion: 0.19
Nodes (13): DashboardPage(), metadata, AppLayout(), metadata, DashboardHeader(), DashboardMobileMenu(), DashboardSidebar(), user (+5 more)

### Community 34 - "Route Layouts"
Cohesion: 0.13
Nodes (7): AuthLayout(), LegalLayout(), PathsLayout(), Navbar(), renderNavbar(), session, AuthBottomBar()

### Community 35 - "Paths Index & Envelope"
Cohesion: 0.16
Nodes (10): metadata, PathsIndexPage(), paginatedSchema(), PathSummary, pathSummarySchema, getPaths(), usePathsQuery(), FirstPathRedirect() (+2 more)

### Community 36 - "TypeScript Config"
Cohesion: 0.11
Nodes (18): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+10 more)

### Community 37 - "Clean Export Script"
Cohesion: 0.12
Nodes (13): assets, cleaned, EXT, html, [input, output, flag, assetsDir], md5(), repoFiles, repoHashes (+5 more)

### Community 38 - "Mentores Landing Plan"
Cohesion: 0.19
Nodes (18): Mentores en la landing implementation plan, Task 1 profile experienceStartedAt, Task 2 home mentors schema and query, Task 3 landing section uses API, Task 4 admin landing schemas query mutation, Task 5 admin landing form in user panel, Admin and role panels design, Dashboard varies by role (+10 more)

### Community 39 - "Auth Schema"
Cohesion: 0.16
Nodes (11): academyRoleSchema, PathRole, PathRoleType, validUser, userSchema, academyRoleLabels, OPTIONS, RoleFilter() (+3 more)

### Community 40 - "Path Detail UI"
Cohesion: 0.22
Nodes (10): PathDetailProps, PathsError(), PathsErrorProps, PathsSection(), PathsSkeleton(), PathsSkeletonProps, getPathDetail(), pathDetailQuery() (+2 more)

### Community 41 - "Account Block & Chevron"
Cohesion: 0.15
Nodes (10): ChevronIcon(), IProps, AccountBlock(), AccountBlockProps, currentUser, menu, logout, me (+2 more)

### Community 42 - "Path Icons"
Cohesion: 0.16
Nodes (12): InitiatedPathIcon(), IProps, IProps, WandererPathIcon(), getPathIcon(), PathIcon, pathIcons, PathHero() (+4 more)

### Community 43 - "Test Dependencies"
Cohesion: 0.12
Nodes (15): eslint-plugin-boundaries@^4.2.2, @testing-library/dom@^10.4.2, @testing-library/jest-dom@^6.9.1, typescript@^5, wrangler@^4.150.0, name, pnpm, onlyBuiltDependencies (+7 more)

### Community 44 - "SEO Robots & Sitemap"
Cohesion: 0.22
Nodes (7): pages, SitemapPage, CONTACT_EMAIL, SITE_NAME, SITE_URL, company, LegalDocumentContent

### Community 45 - "Mentor Landing Form"
Cohesion: 0.26
Nodes (9): LandingFormProps, setup(), toMentorLandingFormValues(), useMentorLandingForm(), MentorLanding, mentorLandingFormSchema, MentorLandingFormValues, mentorLandingSchema (+1 more)

### Community 46 - "Feature Architecture"
Cohesion: 0.20
Nodes (14): Auth feature (login, register, recover password), AuthLayout, Dashboard feature (protected layout and home), DashboardLayout (sidebar and header), emailField zod schema, InputController (react-hook-form adapter), Learning paths constants (iniciated, wanderer), LoginPage (+6 more)

### Community 47 - "Admin Users Route"
Cohesion: 0.19
Nodes (10): metadata, UsersRoute(), UsersRouteProps, UsersAdmin(), UsersPagination(), UsersPaginationProps, getUsers(), USERS_PAGE_SIZE (+2 more)

### Community 48 - "Sword & Crown Icons"
Cohesion: 0.21
Nodes (10): CrownIcon(), IProps, IProps, SwordHiltVerticalIcon(), PathTrail(), PathTrailProps, RankStep(), RankStepProps (+2 more)

### Community 49 - "Navbar"
Cohesion: 0.19
Nodes (9): mobileItems, NavbarProps, NavLink(), NavLinkProps, INavAnimation, navAnimation, mobileNavLinks, navLinks (+1 more)

### Community 50 - "Legal Document UI"
Cohesion: 0.20
Nodes (10): LegalDocumentProps, LegalHero(), LegalHeroProps, LegalSection(), LegalSectionProps, LegalToc(), LegalTocProps, LegalItem (+2 more)

### Community 51 - "Image Resize"
Cohesion: 0.20
Nodes (7): ACCEPTED_TYPES, InvalidImageError, isUploadable(), resizeImage(), Canvas, photo, toBlob()

### Community 52 - "Dashboard Path Page"
Cohesion: 0.27
Nodes (9): DashboardPathPage(), DashboardPathPageProps, metadata, metadata, PathPage(), PathPageProps, PathDetail(), PathTabs() (+1 more)

### Community 53 - "User Search Form"
Cohesion: 0.26
Nodes (6): UserSearchForm(), UserSearchFormProps, Harness(), useUserSearchForm(), UserSearchFormValues, userSearchSchema

### Community 54 - "Features Roadmap"
Cohesion: 0.21
Nodes (12): Features roadmap, MVP critical path 1 2 3 4 6, Legal pages phase 0, Feature 1-B mentors on landing, MVP app features 1 to 7, Learning paths feature 2, Talent showcase feature 12, Service operation rules (+4 more)

### Community 55 - "Profile Page"
Cohesion: 0.27
Nodes (6): metadata, ProfilePage(), getProfile(), useProfileQuery(), ProfileSection(), state

### Community 56 - "Path Card"
Cohesion: 0.23
Nodes (7): IProps, SwordHilt(), PathCard(), PathCardProps, PathCardStat, props, SwordRule()

### Community 57 - "Home Layout"
Cohesion: 0.33
Nodes (5): HomeLayout(), SVGComponent(), HomeNavbar(), SERVICES_SECTION_ID, useIsPastSection()

### Community 58 - "Marketing Layout & Footer"
Cohesion: 0.31
Nodes (7): MarketingLayout(), FooterColumn(), FooterColumnProps, Footer(), accountLinks, legalLinks, NavItem

### Community 59 - "Users Table"
Cohesion: 0.24
Nodes (7): User, emptyMessage(), admin, initiated, mentor, UsersTable(), UsersTableProps

### Community 60 - "Certification UI"
Cohesion: 0.29
Nodes (8): IProps, ShieldIcon(), CertificationItem(), CertificationItemProps, RequiredCertifications(), RequiredCertificationsProps, RequiredCertification, providerLabel()

### Community 61 - "Avatar"
Cohesion: 0.31
Nodes (5): Avatar(), AvatarProps, getInitials(), AccountMenu(), menu

### Community 62 - "User Panel Tests"
Cohesion: 0.20
Nodes (8): initiated, landing, mentorUser, mockGets(), ok(), paths, user, wanderer

### Community 63 - "Profile Photo"
Cohesion: 0.24
Nodes (6): ProfilePhoto(), ProfilePhotoProps, base, file, mutation, usePhotoPicker()

### Community 64 - "OAuth Design"
Cohesion: 0.27
Nodes (10): Form rules react-hook-form zod InputController, OAuth design, OAuth authorization code with PKCE, OAuth providers Google GitHub LinkedIn, Registration and email design, Email verification and password reset, Password 8 to 128 characters, Real session design (+2 more)

### Community 65 - "NPM Scripts"
Cohesion: 0.20
Nodes (10): scripts, build, cf-typegen, deploy, dev, lint, preview, start (+2 more)

### Community 66 - "Password Recovery"
Cohesion: 0.31
Nodes (6): metadata, RecoverPasswordPage(), RecoverPassword(), RecoverPasswordForm(), RecoverPasswordFormProps, useRecoverPasswordForm()

### Community 67 - "Privacy & Terms"
Cohesion: 0.33
Nodes (7): metadata, PrivacyPage(), metadata, TermsPage(), LegalDocument(), privacy, terms

### Community 68 - "Users Admin URL Tests"
Cohesion: 0.31
Nodes (4): current, router, useUsersAdminUrl(), navigate()

### Community 69 - "API Rules & Paths Design"
Cohesion: 0.28
Nodes (9): API endpoint rules with apiClient and TanStack Query, Contact flow as canonical example, Paths design, Paths API contract, PathCard enhancement, Removal of contact email sending, Sword trail path detail, Paths preview HTML (+1 more)

### Community 70 - "Users Admin URL Params"
Cohesion: 0.39
Nodes (6): AcademyRole, RawParams, readAcademyRole(), readUsersAdminParams(), single(), UsersAdminParams

### Community 71 - "Logos"
Cohesion: 0.33
Nodes (6): Logo(), LogoSwordvoice(), MotionLogo, MotionLogoSV, NavbarLogo(), NavbarLogoProps

### Community 72 - "User Panel"
Cohesion: 0.31
Nodes (4): UserPanel(), UserPanelProps, PathRoleRow(), useDialog()

### Community 73 - "Haiku Agents Plan"
Cohesion: 0.25
Nodes (5): ESLint boundaries and restricted-imports rules, File Map (end state), Haiku Agents + Conventions Implementation Plan, Next.js 15 + zod + react-hook-form + TanStack Query stack, Task 7 ESLint enforcement

### Community 74 - "Hero Section"
Cohesion: 0.39
Nodes (4): homeAnimation, IHomeAnimation, useScrollToTopOnMount(), scrollToTop()

### Community 75 - "Product Views Plan"
Cohesion: 0.29
Nodes (6): docs/architecture/conventions.md, Vistas de producto implementation plan, ButtonLink component, Global Footer, Route groups (marketing, auth, app), Sitemap and robots configuration

### Community 76 - "Dashboard Slots"
Cohesion: 0.48
Nodes (4): DashboardSlot(), DashboardSlotProps, DashboardSlotContent, dashboardSlots

### Community 77 - "Server Env"
Cohesion: 0.33
Nodes (4): server-only@^0.0.1, server-only, ServerEnv, serverEnvSchema

### Community 78 - "Vite Test Config"
Cohesion: 0.33
Nodes (4): vite-tsconfig-paths@^5.1.4, @vitejs/plugin-react@^4.7.0, vite-tsconfig-paths, @vitejs/plugin-react

### Community 79 - "Home Background Image"
Cohesion: 0.40
Nodes (4): Code editor monitors with debug output, Developer workstation scene, Hand-drawn sensor alarm flowchart, Tablet showing code editor

### Community 80 - "About Background Image"
Cohesion: 0.40
Nodes (5): What Is SwordVoice Background Image, Developer Workstation Scene, Monitors With Terminal and Code Output, Notebook, Pen and Paper Sketch, Tablet Showing Code Editor

### Community 81 - "Root Layout"
Cohesion: 0.40
Nodes (5): inter, metadata, RootLayout(), sedgwick, Providers()

### Community 82 - "Contact Form UI"
Cohesion: 0.53
Nodes (3): World(), ContactForm(), useContactForm()

### Community 83 - "Dashboard Menu Tests"
Cohesion: 0.33
Nodes (4): currentUser, menu, nav, NavItem

### Community 84 - "Contact Background Image"
Cohesion: 0.60
Nodes (4): contactUs.jpg background image, Faceted geometric line-art decoration (gem/polyhedron outlines) in corners, Textured plaster wall lit by warm spotlight, Dark-room wall lamp with flexible gooseneck arm

### Community 85 - "Our SwordVoices Background"
Cohesion: 0.60
Nodes (4): ourSwordVoicesBackground.jpg (hero background image), Code editor screens (multi-monitor), Developer at desk (over-the-shoulder shot), Paper flowchart sketch on desk

### Community 86 - "Tailwind Config"
Cohesion: 0.50
Nodes (3): tailwindcss@^3.3.0, tailwindcss, config

### Community 88 - "Profile Query Tests"
Cohesion: 0.67
Nodes (3): createTestClient(), profile, wrapper()

### Community 90 - "Legal Feature"
Cohesion: 0.67
Nodes (3): Company legal data placeholders, Legal feature (Terms and Privacy), LegalLayout

## Ambiguous Edges - Review These
- `LoginPage` → `SocialLoginButton (built, not mounted)`  [AMBIGUOUS]
  docs/superpowers/plans/2026-10-14-vistas-de-producto.md · relation: conceptually_related_to
- `apiClient (single axios instance)` → `useOAuthSignInMutation (POST /auth/oauth/:provider)`  [AMBIGUOUS]
  docs/superpowers/plans/2026-10-19-oauth.md · relation: references
- `request() HTTP function` → `useOAuthSignInMutation (POST /auth/oauth/:provider)`  [AMBIGUOUS]
  docs/superpowers/plans/2026-10-19-oauth.md · relation: conceptually_related_to

## Knowledge Gaps
- **63 isolated node(s):** `next/core-web-vitals`, `next/typescript`, `RFC-7636`, `Developer prohibited actions`, `Developer final report format` (+58 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 557 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **13 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `Register Form` to `Env & OAuth PKCE`, `Route Test Tooling`, `Social Icons`, `Admin Guard & Roles`, `Auth Pages & OAuth Callback`, `Login Form`, `Not-Found & Routes`, `Token Refresh`, `Home Sections & Motion`, `Notifications & Admin Messages`, `React Query & Providers`, `Form Inputs`, `API Errors & Mentor Query`, `Learning Paths Data`, `Path Progress & Schemas`, `Profile Schema & Upload`, `Error Pages`, `Mobile Menu`, `Dependencies & Build Config`, `API Client`, `Dashboard Pages`, `Route Layouts`, `Paths Index & Envelope`, `Path Icons`, `Test Dependencies`, `Mentor Landing Form`, `Sword & Crown Icons`, `Navbar`, `User Search Form`, `Path Card`, `Home Layout`, `Marketing Layout & Footer`, `User Panel Tests`, `Profile Photo`, `Logos`, `User Panel`, `Hero Section`, `Profile Query Tests`?**
  _High betweenness centrality (0.237) - this node is a cross-community bridge._
- **What connects `next/core-web-vitals`, `next/typescript`, `RFC-7636` to the rest of the system?**
  _63 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Env & OAuth PKCE` be split into smaller, more focused modules?**
  _Cohesion score 0.05311871227364185 - nodes in this community are weakly interconnected._
- **Why does `Architecture conventions` connect `Agents & Project Rules` to `OAuth Design`, `API Rules & Paths Design`, `Mentores Landing Plan`, `Haiku Agents Plan`, `Registro y Correo Plan`, `App Router Rules Plan`?**
  _High betweenness centrality (0.163) - this node is a cross-community bridge._
- **Should `Route Test Tooling` be split into smaller, more focused modules?**
  _Cohesion score 0.06784260515603799 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `LoginPage` and `SocialLoginButton (built, not mounted)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `apiClient (single axios instance)` and `useOAuthSignInMutation (POST /auth/oauth/:provider)`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._