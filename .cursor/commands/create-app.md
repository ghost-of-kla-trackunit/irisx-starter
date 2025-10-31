# Create IrisX App

You are helping a user create a new IrisX App with appropriate extensions. Follow this browser-driven iterative development workflow.

## Core Principles

### Real Data First

**CRITICAL: Always use Trackunit's GraphQL API for data** - never mock data unless explicitly requested.

- Use **Trackunit MCP** `introspect-schema` to discover available data
- Use **Trackunit MCP** `validate-query` to test queries before implementing
- See @irisx-app-sdk-graphql for implementation patterns

### UI Components

**Use Trackunit Component Library** for consistent UI:

- Use **Trackunit MCP** `get-story-code` to find components and patterns
- See @tables-and-sorting, @react-core-hooks for details

### Browser Testing

**Follow browser-first development workflow**:

- See @browser-irisx-development for complete browser testing procedures
- Always verify in browser after each code change
- Check lints first, then reload browser and verify

## Development Workflow

### Phase 1: Planning

**1. Analyze Requirements**
If not already described, ask: "What functionality do you want to build?"

**2. Create Implementation Plan**
Before any coding, create a detailed plan that **MUST follow this structure**:

**Phase 1: Project Setup**

- Create app with `@trackunit/iris-app:create [app-name]`
- Create extensions with `@trackunit/iris-app:extend` (list each extension)
- Start dev server in background

**Phase 2: Browser Verification (CRITICAL GATE)**

- Open browser to https://new.manager.trackunit.com/goto/iris-app-dev
- Wait for user login (2-4 minutes)
- Enable "Use Local Apps" toggle if not already enabled
- Navigate to extension location based on type (see @browser-irisx-development):
  - FLEET_EXTENSION: Main menu → App name
  - ASSET_HOME_EXTENSION: Assets → Select asset → Extension tab
  - SITE_HOME_EXTENSION: Sites → Select site → Extension tab
  - WIDGET_EXTENSION: Dashboard → Add Widget → Find widget
- Take snapshot to verify extension loads
- Check console for errors
- **STOP - Must confirm extension working in browser before Phase 3**

**Phase 3: Feature Implementation (One at a Time)**
For EACH feature, list as separate item:

- Feature 1: [Name]
  - Prerequisites: [GraphQL setup/scopes/packages needed for THIS feature only]
  - Implementation: [What to build]
  - Validation: Check lints (zero tolerance), then browser test
  - Browser test: [What to verify]
- Feature 2: [Name]
  - Prerequisites: [Any new tools needed for THIS feature]
  - Implementation: [What to build]
  - Validation: Check lints (zero tolerance), then browser test
  - Browser test: [What to verify]

(Continue for all features)

**Phase 4: Final Verification**

- Run lints on all files (zero errors)
- End-to-end browser testing
- Documentation completion

**Plan Details:**

- App name: [kebab-case, descriptive]
- Extension types: [List types from @irisx-app-sdk]
- Data sources: [GraphQL queries, CustomFields needed]
- UI components: [Components from Trackunit library]
- Manifest config: [Scopes, CSP headers if needed]

**3. Present Plan to User**
Show the complete plan with:

- **Browser flow explicitly documented** in Phase 2 with the URL https://new.manager.trackunit.com/goto/iris-app-dev
- Navigation steps for the specific extension type(s)
- Browser-first workflow clearly outlined
  Confirm with user before proceeding.

### Phase 2: Project Setup

**4. Create App and Extensions ONLY**

```bash
npx nx generate @trackunit/iris-app:create [app-name]
npx nx g @trackunit/iris-app:extend --name=[extension-name] --directory=[feature-name] --type=[EXTENSION_TYPE]
```

**5. Start Development Server Immediately**
Run in background terminal right after creation:

```bash
npx nx run [app-name]:serve
```

**6. Open Browser and Verify Basics Work**
**CRITICAL: Do this BEFORE any GraphQL setup or UI implementation**

Follow the complete browser setup workflow in @browser-irisx-development:

- Navigate to https://new.manager.trackunit.com/goto/iris-app-dev (NEVER localhost!)
- Wait for user login (be patient, 2-4 minutes)
- Enable "Use Local Apps" toggle in sidebar if not already enabled
- Navigate to extension location based on type:
  - FLEET_EXTENSION: Main menu → Look for app name
  - ASSET_HOME_EXTENSION: Assets → Open any asset → Look for extension tab
  - SITE_HOME_EXTENSION: Sites → Open any site → Look for extension tab
  - WIDGET_EXTENSION: Dashboard → Add Widget → Find widget
- Take snapshot to verify extension loads
- Check console for errors using browser_console_messages

**STOP HERE: Do not proceed to Phase 3 until extension is confirmed working in browser**

### Phase 3: Iterative Feature Development

**7. Create Documentation**
Create `/docs/[app-name].md` following @structured-development with the plan and architecture.

**8. For Each Feature in Plan (ONE AT A TIME)**

For each feature, follow this exact workflow:

**a) Setup prerequisites for this feature ONLY**:

- If feature needs GraphQL: Install GraphQL tools NOW
  ```bash
  npm install @trackunit/react-graphql-tools
  npx nx generate @trackunit/react-graphql-tools:add-graphql --project=[project-name]
  ```
- If feature needs specific scopes: Update manifest NOW
- If feature needs CustomFields: Configure manifest NOW
- Use Trackunit MCP to discover data/components needed for THIS feature

**b) Implement the feature**:

- Write code changes for ONE feature only
- Keep changes small and focused (single metric, single UI component, etc.)
- If building multiple similar items (e.g., 3 KPI cards), do them one at a time

**c) Check for lint and TypeScript errors**:

- Run `read_lints` on the files you just modified
- Fix ALL errors immediately
- Zero tolerance: Do not proceed with any linter or TypeScript errors
- Recheck after fixes to confirm all errors are resolved

**d) Reload browser to test**:

- Follow reload strategy in @browser-irisx-development
- Check browser console and network tab for errors
- Verify the feature renders correctly
- Take screenshot if visual changes

**f) Debug if needed**:

- Read console errors from browser
- Check network requests for GraphQL/API issues
- Adjust code and repeat from step c) (check lints, then reload browser) until feature works
- DO NOT move forward until this feature is working

**g) Update documentation**:

- Mark feature as completed in `/docs/[app-name].md`
- Document any important findings or gotchas

**h) Move to next feature**:

- Only proceed when current feature is verified working in browser with zero errors
- Repeat entire process for next feature in plan

**9. Continuous Validation Rules**
Throughout all of Phase 3:

- After EVERY code change: Check lints first, then reload browser (@browser-irisx-development)
- Fix ALL lint and TypeScript errors immediately (zero tolerance)
- Check browser console for errors after each reload
- Never implement multiple features without full validation between them

### Phase 4: Completion

**10. Final Verification**

- Run `read_lints` on all modified files to ensure zero errors
- Test all features end-to-end in browser (@browser-irisx-development)
- Verify data loads correctly (real GraphQL data)
- Take screenshots of working features

**11. Summary**
Inform the user:

- All features implemented and verified in browser with zero errors
- No linter or TypeScript errors remaining
- Documentation at `docs/[app-name].md`
- App running at local dev server
- **Important**: User must deploy via Trackunit marketplace (never auto-submit)

## Critical Development Rules

### Strict Browser-First Workflow

**Follow this exact order:**

1. Create app + extensions
2. Start dev server immediately
3. Open browser and verify extension loads (@browser-irisx-development)
4. **STOP - Do not proceed without browser verification**
5. Implement ONE feature with prerequisites
6. Check lints and fix ALL errors (zero tolerance)
7. Reload browser and verify that ONE feature (@browser-irisx-development)
8. Repeat steps 5-7 for each remaining feature

### Feature Implementation Rules

- **One feature at a time** - even if building similar components
- **Prerequisites on-demand** - set up GraphQL/scopes only when needed for current feature
- **Zero tolerance for errors** - fix all lint and TypeScript errors immediately after code changes
- **Test completely** - verify working in browser before moving on
- **Small incremental changes** - easier to debug when issues arise
- **Continuous validation** - lint check, then browser test after every change

### Validation Checklist

After EVERY code change:

1. Run `read_lints` on modified files
2. Fix ALL linter and TypeScript errors (zero tolerance)
3. Reload browser (see @browser-irisx-development for reload strategy)
4. Check browser console and network tab for errors
5. Verify UI renders correctly
6. Take screenshot if visual changes
7. Fix any issues before proceeding

### Data & UI Development

- **GraphQL**: Use Trackunit MCP `introspect-schema` and `validate-query`, then implement per @irisx-app-sdk-graphql
- **Components**: Use Trackunit MCP `get-story-code` to find patterns, implement, verify in browser
- **Real Data**: Always use Trackunit GraphQL API, never mock data unless explicitly requested
