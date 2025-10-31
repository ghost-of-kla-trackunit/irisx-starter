## React Core Hooks Library

Available hooks from `@trackunit/react-core-hooks` for IrisX App development.

### Runtime Hooks

**`useAssetRuntime()`** - Access asset information in asset-scoped extensions

```typescript
const { assetInfo, loading, error } = useAssetRuntime();
// assetInfo.assetId, assetInfo.name, etc.
```

**`useCustomerRuntime()`** - Access customer information

```typescript
const { customerInfo, loading, error } = useCustomerRuntime();
// customerInfo.customerId, customerInfo.name, etc.
```

**`useEventRuntime()`** - Access event information in event-scoped extensions

```typescript
const { eventInfo, loading, error } = useEventRuntime();
// eventInfo.eventId, eventInfo.type, etc.
```

**`useSiteRuntime()`** - Access site information in site-scoped extensions

```typescript
const { siteInfo, loading, error } = useSiteRuntime();
// siteInfo.siteId, siteInfo.name, etc.
```

**`useIrisAppName()`** - Get current app name

```typescript
const { appName, loading, error } = useIrisAppName();
```

**`useIrisAppId()`** - Get current app ID

```typescript
const { irisAppId, loading, error } = useIrisAppId();
```

### Navigation & User Context

**`useNavigateInHost()`** - Navigate within Trackunit Manager

```typescript
const { navigateToAsset, navigateToSite } = useNavigateInHost();
navigateToAsset({ assetId: '123' });
```

**`useHasAccessTo()`** - Check user permissions

```typescript
const hasAccess = useHasAccessTo({ permission: 'assets.read' });
```

**`useCurrentUser()`** - Access current user information

```typescript
const { user } = useCurrentUser();
// user.id, user.email, etc.
```

**`useCurrentUserLanguage()`** - Get/set user language preference

```typescript
const { language, setLanguage } = useCurrentUserLanguage();
```

**`useCurrentUserTimeZonePreference()`** - Get user timezone

```typescript
const { timeZone } = useCurrentUserTimeZonePreference();
```

**`useToken()`** - Access authentication token

```typescript
const { token } = useToken();
```

### UI & Interaction

**`useToast()`** - Show toast notifications

```typescript
const { showToast } = useToast();
showToast({ message: 'Success!', type: 'success' });
```

**`useConfirmationDialog()`** - Show confirmation dialogs

```typescript
const { showConfirmationDialog } = useConfirmationDialog();
const confirmed = await showConfirmationDialog({ message: 'Are you sure?' });
```

**`useModalDialogContext()`** - Manage modal dialogs

```typescript
const { openModal, closeModal } = useModalDialogContext();
```

**`useErrorHandler()`** - Handle errors consistently

```typescript
const { handleError } = useErrorHandler();
handleError(new Error('Something went wrong'));
```

### Data & State Management

**`useLocalStorage()`** - Persist state in localStorage

```typescript
const [value, setValue, reset] = useLocalStorage({
  key: 'myKey',
  defaultState: { count: 0 },
});
```

**`useLocalStorageReducer()`** - localStorage with reducer pattern

```typescript
const [state, dispatch] = useLocalStorageReducer({
  key: 'counterState',
  defaultState: { count: 0 },
  reducer: (state, action) => {
    /* reducer logic */
  },
});
```

**`useAssetSorting()`** - Asset sorting functionality

```typescript
const { sortField, sortDirection, setSorting } = useAssetSorting();
```

**`useFilterBarContext()`** - Filter bar state management

```typescript
const { filters, setFilters, clearFilters } = useFilterBarContext();
```

**`useTimeRange()`** - Time range selection

```typescript
const { timeRange, setTimeRange } = useTimeRange();
```

### Widget Configuration

**`useWidgetConfig()`** - Access widget configuration (synchronous)

```typescript
const config = useWidgetConfig();
```

**`useWidgetConfigAsync()`** - Access widget configuration (asynchronous)

```typescript
const { getData, setData } = useWidgetConfigAsync();
const config = await getConfig();
```

All hooks require their respective providers to be set up in your app's component tree.

```

```
