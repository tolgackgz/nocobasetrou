# NocoBase Client-Side UI Flows and Interactions - Comprehensive Analysis

## Executive Summary

This document provides a thorough exploration of the NocoBase client-side codebase, focusing on user interface flows, interaction patterns, and the complete user journey for key operations. The analysis covers schema initializers, page designers, form builders, block types, action handlers, modals, settings panels, and configuration UIs.

---

## 1. SCHEMA INITIALIZERS ARCHITECTURE

### 1.1 Core Schema Initializer System

**Location:** `/packages/core/client/src/application/schema-initializer/`

The schema initializer system is the foundation for dynamically building the UI. It provides:

- **SchemaInitializer.tsx** - Base class that manages schema initializer configurations
  - Methods: `add()`, `get()`, `remove()`
  - Supports nested item management with dot notation (e.g., `dataBlocks.table`)
  - Hierarchical structure for menu items

- **SchemaInitializerManager.ts** - Singleton manager for all schema initializers
  - Central registry for all initializers in the application
  - Supports lazy initialization (queues actions if initializer not yet registered)
  - Methods: `add()`, `get()`, `addItem()`, `removeItem()`

- **Components:**
  - `SchemaInitializerButton.tsx` - Rendered button for adding items
  - `SchemaInitializerChildren.tsx` - Renders menu items recursively
  - `SchemaInitializerItem.tsx` - Individual menu item component
  - `SchemaInitializerItemGroup.tsx` - Groups items in the menu
  - `SchemaInitializerSubMenu.tsx` - Nested submenu support
  - `SchemaInitializerDivider.tsx` - Divider between menu items
  - `SchemaInitializerSwitch.tsx` - Toggle items on/off
  - `SchemaInitializerActionModal.tsx` - Modal for configuration

### 1.2 Block Initializers (Add Block Flow)

**Location:** `/packages/core/client/src/modules/page/BlockInitializers.tsx`

The "Add block" menu structure:

```
Add Block (main menu)
├── Data blocks
│   ├── Table (TableBlockInitializer)
│   ├── Form (FormBlockInitializer)
│   ├── Details (DetailsBlockInitializer)
│   ├── List (ListBlockInitializer)
│   └── Grid Card (GridCardBlockInitializer)
├── Filter blocks
│   ├── Form (FilterFormBlockInitializer)
│   └── Collapse (FilterCollapseBlockInitializer)
└── Other blocks
    └── Markdown (MarkdownBlockInitializer)
```

**Key Files:**
- `BlockInitializers.tsx` - Configuration using `CompatibleSchemaInitializer`
- `gridRowColWrap` - Wrapper for grid layout

### 1.3 Action Initializers (Add Action Button Flow)

**Location:** `/packages/core/client/src/modules/actions/`

Available actions organized by type:

**Data Manipulation Actions:**
- `CreateActionInitializer` - Add new record (create)
- `UpdateRecordActionInitializer` - Update record
- `DestroyActionInitializer` - Delete record
- `BulkDestroyActionInitializer` - Bulk delete
- `AssociateActionInitializer` - Associate records
- `DisassociateActionInitializer` - Disassociate records
- `EditTableActionInitializer` - Edit table in place

**UI/Navigation Actions:**
- `ViewActionInitializer` - View record in popup/drawer/page
- `PopupActionInitializer` - Generic popup action
- `UpdateActionInitializer` - Edit record in popup/drawer/page
- `LinkActionInitializer` - Link action (navigate or custom URL)
- `RefreshActionInitializer` - Refresh data

**Form Actions:**
- `CreateSubmitActionInitializer` - Submit create form
- `UpdateSubmitActionInitializer` - Submit update form
- `CreateChildInitializer` - Create child record (for hierarchical collections)

**Filter Actions:**
- `FilterActionInitializer` - Apply filters
- `ExpandableActionInitializer` - Toggle expand/collapse

### 1.4 Field Initializers (Add Field Flow)

**Location:** `/packages/core/client/src/modules/fields/`

**Components:**
- `CollectionFieldInitializer.tsx` - Add field to collection (in collection manager)
- `TableCollectionFieldInitializer.tsx` - Add field to table columns

**To Form Fields (Add Field to Form):**
- `formItemInitializers` - Available field types in forms
- `readPrettyFormItemInitializers` - Field types in read-only forms
- `DividerFormItemInitializer` - Add divider
- `MarkdownFormItemInitializer` - Add markdown

**Field Types:**
- Text input, Text area, Number, Date picker, Time picker
- Single select, Multiple select, Cascade select
- Attachment/File manager
- Rich text, JSON, URL
- Tag field, Checkbox, Radio
- Email, Phone, Percent
- Currency, Formula, Record picker
- Sub-form (Nester), Sub-table
- Association fields (Many-to-one, One-to-many, Many-to-many)

---

## 2. PAGE DESIGNERS AND BUILDERS

### 2.1 Page Design System

**Location:** `/packages/core/client/src/schema-settings/GeneralSchemaDesigner.tsx`

The `GeneralSchemaDesigner` component provides the page design toolbar with:
- Drag-and-drop support for moving blocks
- Schema initializer button (add new elements)
- Schema settings button (configure element)
- Delete button (remove element)
- Visual indication of editable areas

**Key Features:**
- Title display showing context (collection name, template type)
- Data source information
- Design mode toggle
- Right-click context menu support

### 2.2 Schema Toolbar System

**Location:** `/packages/core/client/src/schema-settings/GeneralSchemaDesigner.tsx` (SchemaToolbar component)

Unified toolbar for all schema elements:
- **Block Toolbar** (`BlockSchemaToolbar.tsx`) - For data blocks
- **Action Toolbar** (`ActionSchemaToolbar.tsx`) - For action buttons
- **Form Item Toolbar** (`FormItemSchemaToolbar.tsx`) - For form fields
- **Table Column Toolbar** (`TableColumnSchemaToolbar.tsx`) - For table columns

### 2.3 Design Mode Activation

The designer is activated through context:
- `useDesignable()` hook - Provides design context
- `SchemaComponentContext` - Global design mode indicator
- Designs are visible only when in edit/design mode

### 2.4 Page Structure

Typical page schema structure:

```
Page (Root)
├── Grid (layout container)
│   ├── Grid.Row
│   │   └── Grid.Col
│   │       └── Block (CardItem)
│   │           ├── BlockTitle
│   │           ├── ActionBar (for block actions)
│   │           │   └── Action buttons (refresh, filter, add new, etc.)
│   │           └── BlockContent
│   │               ├── Table, Form, Details, etc.
│   │               └── Row/Item Actions
│   └── ...
└── PagePopups (modal/drawer containers)
```

---

## 3. FORM BUILDERS AND FIELD TYPES

### 3.1 Form Block Types

**Create Form (`createCreateFormBlockUISchema()`):**
- Used for creating new records
- Located in `/packages/core/client/src/modules/blocks/data-blocks/form/`
- Schema provider: `FormBlockProvider`
- Data action: 'create'

**Edit/Update Form (`createEditFormBlockUISchema()`):**
- Used for editing existing records
- Same location as above
- Schema provider: `FormBlockProvider`
- Data action: 'update'

**Read-only Form (Details/View Form):**
- Located in `/packages/core/client/src/modules/blocks/data-blocks/details-single/`
- Component: `RecordReadPrettyFormBlockInitializer`
- Uses `ReadPrettyFormItemInitializers` for fields

**Filter Form:**
- Located in `/packages/core/client/src/modules/blocks/filter-blocks/form/`
- Component: `FilterFormBlockInitializer`
- For filtering data in other blocks

### 3.2 Form Configuration

**FormBlockProvider Properties:**
- `collection` - Which collection to use
- `action` - 'create' or 'update'
- `useFormBlockProps` - Hook for form behavior
- `useFormActiveFields` - Hook for determining visible fields

**Form Schema Structure:**

```
Form Block
├── Grid (field layout)
│   └── Form Item (for each field)
│       ├── Label
│       ├── Field Component
│       │   (Text input, Select, Date, File upload, etc.)
│       └── Validation messages
├── Action Bar (form actions)
│   └── Action buttons (Submit, Reset, etc.)
└── Form validation/submission handling
```

### 3.3 Field Types and Components

**Basic Fields:**
- **Input** (`Input`) - Text input
- **Input.TextArea** - Multi-line text
- **Input.Number** - Numeric input
- **Input.JSON** - JSON editor
- **Input.URL** - URL input
- **Input.Preview** - Read-only display

**Selection Fields:**
- **Select** - Single select dropdown
- **Select (Multiple)** - Multi-select
- **Checkbox** - Boolean checkbox
- **Radio** - Radio button group
- **Cascade** - Cascading select

**Date/Time Fields:**
- **DatePicker** - Date selection
- **DatePicker (Range)** - Date range selection
- **TimePicker** - Time selection
- **UnixTimestamp** - Unix timestamp input

**File/Media Fields:**
- **FileManager** - File upload/management
- **Attachment** - Multiple file upload
- **Preview** - File preview component

**Rich Content Fields:**
- **RichText** - WYSIWYG editor
- **Markdown** - Markdown editor
- **MarkdownVditor** - Enhanced markdown editor

**Relationship Fields:**
- **Picker** - Record picker (many-to-one associations)
- **AssociationSelect** - Select associated records
- **SubForm** (Nester) - Embedded sub-form
- **SubTable** - Embedded table for one-to-many
- **SubTable (Popover)** - Sub-table in popover

**Other Fields:**
- **Tag** - Tag selection
- **Percent** - Percentage input
- **Currency** - Currency input
- **Formula** - Formula display (read-only)
- **Divider** - Visual divider

### 3.4 Field Settings

**Settings Panel Located In:**
`/packages/core/client/src/modules/fields/component/*/[FieldName]ComponentFieldSettings.tsx`

Each field type has configuration for:
- Display label
- Default value
- Validation rules
- Visibility conditions
- Data source configuration
- Display format
- Field width/size

---

## 4. BLOCK TYPES

### 4.1 Data Blocks

**Table Block** (`TableBlockInitializer` → `createTableBlockUISchema()`)
- Component: `TableV2` (or legacy `Table`)
- Features:
  - Configurable columns
  - Row selection (checkbox)
  - Sorting, filtering, pagination
  - Action column for row actions
  - Drag-to-sort capability
  - Toolbar actions (refresh, filter, add, etc.)
- Schema file: `/packages/core/client/src/modules/blocks/data-blocks/table/createTableBlockUISchema.ts`

**Form Block** (`FormBlockInitializer` → `createCreateFormBlockUISchema()`)
- Used for: Creating records
- Component: `Form`
- Features:
  - Multi-step forms (tabs)
  - Nested forms
  - Field validation
  - Auto-save capability
  - Conditional visibility
- Schema files:
  - Create: `createCreateFormBlockUISchema.ts`
  - Edit: `createEditFormBlockUISchema.ts`

**Details Block** (`DetailsBlockInitializer`)
- Two variants:
  - Single Details: `RecordReadPrettyFormBlockInitializer` (single record)
  - Multi Details: `DetailsBlockInitializer` (with pagination)
- Component: `ReadPrettyForm` (read-only)
- Features:
  - Read-only display
  - Related record links
  - Actions for edit/delete

**List Block** (`ListBlockInitializer` → `createListBlockUISchema()`)
- Component: `List`
- Features:
  - Card-based display
  - Customizable item layout
  - Item actions
  - Pagination
- Settings: `/packages/core/client/src/modules/blocks/data-blocks/list/listBlockSettings.ts`

**Grid Card Block** (`GridCardBlockInitializer` → `createGridCardBlockUISchema()`)
- Component: `GridCard`
- Features:
  - Grid layout for cards
  - Custom card templates
  - Item actions
  - Responsive design
- Settings: `/packages/core/client/src/modules/blocks/data-blocks/grid-card/gridCardBlockSettings.ts`

**Table Selector Block** (`TableSelectorInitializer`)
- Component: `TableSelector`
- Purpose: Select records from a table
- Used in: Record pickers, association fields

### 4.2 Filter Blocks

**Filter Form** (`FilterFormBlockInitializer`)
- Component: `Form` (configured for filtering)
- Purpose: Filter other blocks
- Features:
  - Multiple filter conditions
  - Filter operators
  - Clear filters button
  - Dynamic field selection
- Schema: `/packages/core/client/src/modules/blocks/filter-blocks/form/createFilterFormBlockSchema.ts`
- Settings: `/packages/core/client/src/modules/blocks/filter-blocks/form/filterFormBlockSettings.ts`

**Filter Collapse** (`FilterCollapseBlockInitializer`)
- Component: `Collapse`
- Purpose: Collapsible filter interface
- Features:
  - Expandable filter groups
  - Field-based filters
  - Toggle filters
- Schema: `/packages/core/client/src/modules/blocks/filter-blocks/collapse/createFilterCollapseBlockSchema.ts`

### 4.3 Other Blocks

**Markdown Block** (`MarkdownBlockInitializer`)
- Component: `Markdown`
- Purpose: Display markdown content
- Features:
  - WYSIWYG markdown editor
  - Markdown preview
- Settings: `/packages/core/client/src/modules/blocks/other-blocks/markdown/markdownBlockSettings.ts`

### 4.4 Block Providers (Data Management)

Each block type has a corresponding provider:

| Block Type | Provider | Location |
|-----------|----------|----------|
| Table | `TableBlockProvider` | `block-provider/TableBlockProvider.tsx` |
| Form | `FormBlockProvider` | `block-provider/FormBlockProvider.tsx` |
| Details | `DetailsBlockProvider` | `block-provider/DetailsBlockProvider.tsx` |
| Filter Form | `FilterFormBlockProvider` | `block-provider/FilterFormBlockProvider.tsx` |
| Table Selector | `TableSelectorProvider` | `block-provider/TableSelectorProvider.tsx` |

**Provider Responsibilities:**
- Data fetching and caching
- Action handling
- Event management
- Context provision for child components

---

## 5. ACTION BUTTONS AND HANDLERS

### 5.1 Action Button Architecture

**Core Components:**
- `Action.tsx` - Base action component
- `Action.Modal.tsx` - Action that opens modal
- `Action.Drawer.tsx` - Action that opens drawer
- `Action.Page.tsx` - Action that opens page
- `Action.Link.tsx` - Link action
- `Action.Container.tsx` - Container for action content

### 5.2 Action Settings

Each action type has settings located in:
`/packages/core/client/src/modules/actions/[action-type]/[actionType]ActionSettings.tsx`

**Common Settings:**
- Button title
- Button icon
- Button type (primary, default, dashed, text, link)
- Icon color
- Visibility conditions (linkage rules)
- Open mode (drawer/modal/page)
- Open size (large, middle, small)
- Data refresh after action

**Action-Specific Settings:**

| Action | Settings File | Key Configs |
|--------|--------------|------------|
| Create (Add new) | `addNewActionSettings.tsx` | Open mode, child collections |
| Update (Edit) | `editActionSettings.tsx` | Record loading, form binding |
| Delete | `deleteActionSettings.tsx` | Confirmation, bulk delete |
| Link | `customizeLinkActionSettings.tsx` | URL, open in new tab |
| Filter | `filterActionSettings.tsx` | Filter targets, operators |
| Refresh | `refreshActionSettings.tsx` | Refresh targets |

### 5.3 Action Flow Diagram

```
User clicks button
    ↓
Action.tsx renders
    ↓
Determine action type
    ↓
Determine open mode (drawer/modal/page)
    ↓
Show popup with:
  ├── ActionContextProvider (manages visibility)
  ├── PopupContextProvider (form state)
  └── Content (form/list/details)
    ↓
User completes action
    ↓
Submit handler executes
    ↓
API call with action type (create/update/delete)
    ↓
Refresh affected blocks
    ↓
Close popup
```

### 5.4 Action Initializers Settings

**File:** `/packages/core/client/src/modules/actions/[action-type]/[actionType]ActionInitializer.tsx`

Creates schema with:
- `x-action` - Action identifier (create, update, destroy, etc.)
- `x-acl-action` - Permission check
- `x-toolbar` - Toolbar component
- `x-settings` - Settings panel reference
- `x-component` - Component to render (Action)
- `x-component-props` - Button configuration

---

## 6. MODAL DIALOGS AND POPUPS

### 6.1 Popup Types

**Three Open Modes:**

1. **Drawer** (`ActionDrawer`)
   - Slides in from right side
   - Can be large, middle, or small
   - Component: `/packages/core/client/src/schema-component/antd/action/Action.Drawer.tsx`

2. **Modal** (`ActionModal`)
   - Centered dialog box
   - Can be large, middle, or small
   - Component: `/packages/core/client/src/schema-component/antd/action/Action.Modal.tsx`

3. **Page** (`ActionPage`)
   - Full page view
   - Replaces current page
   - Component: `/packages/core/client/src/schema-component/antd/action/Action.Page.tsx`

### 6.2 Popup Management

**OpenModeProvider:**
- Location: `/packages/core/client/src/modules/popup/OpenModeProvider.tsx`
- Manages default open mode globally
- Allows overriding per action
- Supports mobile detection

**PopupContextProvider:**
- Location: `/packages/core/client/src/modules/popup/PopupContextProvider.tsx`
- Manages popup visibility state
- Form value change tracking
- Integrates with URL-based state management

**ActionContextProvider:**
- Provides to popup content:
  - `visible` - Visibility state
  - `setVisible` - Toggle function
  - `openMode` - Current mode
  - `openSize` - Current size
  - `formValueChanged` - Track form changes

### 6.3 Popup Content Structure

```
Action.Modal/Drawer/Page
├── Title Bar
├── Content Area
│   ├── Grid (layout)
│   │   └── Block (form, table, details, etc.)
│   └── Block Actions (nested)
├── Tabs (optional)
│   ├── Tab 1 (form)
│   ├── Tab 2 (related records)
│   └── Tab 3 (more info)
└── Footer
    ├── Close button
    └── Action buttons (Submit, Save, etc.)
```

### 6.4 Modal Configuration Example

**Creating modal for "View Record":**

```typescript
// viewActionSettings.tsx
{
  'x-component': 'Action',
  'x-component-props': {
    openMode: 'drawer', // or 'modal' or 'page'
    openSize: 'large',
    type: 'default',
    icon: 'EyeOutlined',
  },
  properties: {
    drawer: {
      'x-component': 'Action.Drawer', // or Action.Modal, Action.Page
      'x-component-props': {
        className: 'nb-action-popup',
      },
      properties: {
        grid: {
          'x-component': 'Grid',
          'x-initializer': 'popup:view:addBlock',
          properties: {
            // Block definitions
          },
        },
      },
    },
  },
}
```

---

## 7. SETTINGS PANELS AND CONFIGURATION UIS

### 7.1 Schema Settings System

**Location:** `/packages/core/client/src/application/schema-settings/`

The schema settings system manages configuration panels for UI elements.

**Core Components:**
- `SchemaSettings.tsx` - Settings definition class
- `SchemaSettingsManager.ts` - Central registry
- `SchemaSettingsDropdown.tsx` - Dropdown menu component
- `SchemaSettingsChildren.tsx` - Renders settings items

### 7.2 Settings Item Types

**Common Settings Items:**
- `SchemaSettingsModalItem` - Opens a modal for configuration
- `SchemaSettingsSwitchItem` - Toggle setting on/off
- `SchemaSettingsSelect` - Dropdown selection
- `SchemaSettingsText` - Text input
- `SchemaSettingsRemove` - Delete element

**Specialized Settings Items:**

| Item Type | Purpose | File |
|-----------|---------|------|
| `ButtonEditor` | Edit button appearance | `Action.Designer.tsx` |
| `SchemaSettingsOpenModeSchemaItems` | Configure open mode | `SchemaSettingOpenModeSchemaItems` |
| `SchemaSettingsLinkageRules` | Define conditional visibility | `LinkageRules/index.tsx` |
| `SchemaSettingsDataScope` | Filter data by permission | `SchemaSettingsDataScope.tsx` |
| `SchemaSettingsEnableChildCollections` | Enable operations on child collections | `EnableChildCollections/index.tsx` |
| `SchemaSettingsConnectDataBlocks` | Link blocks together | `SchemaSettingsConnectDataBlocks.tsx` |
| `SchemaSettingsTemplate` | Select block template | `SchemaSettingsTemplate.tsx` |

### 7.3 Block Settings Examples

**Table Block Settings:**
- File: `/packages/core/client/src/modules/blocks/data-blocks/table/tableBlockSettings.tsx`
- Options:
  - Drag to sort enable/disable
  - Display index column
  - Page size
  - Row height
  - Column width
  - Data scope filters

**Form Block Settings:**
- File: `/packages/core/client/src/modules/blocks/data-blocks/form/createFormBlockSettings.tsx`
- Options:
  - Auto-fill related fields
  - Request action type
  - Resetting fields
  - Submit button visibility

**Column Settings:**
- File: `/packages/core/client/src/modules/blocks/data-blocks/table/tableColumnSettings.tsx`
- Options:
  - Field type
  - Display name
  - Column width
  - Sortable
  - Filterable
  - Visibility

### 7.4 Configuration Panel Layout

```
Settings Dropdown Menu
├── Edit Button
│   └── Modal with button properties
├── Divider
├── Linkage Rules
│   └── Modal for conditional logic
├── Open Mode
│   └── Dropdown: Drawer/Modal/Page
├── Enable Child Collections
│   └── Toggle + settings
├── Divider
└── Remove (Delete element)
```

### 7.5 Data Scope Configuration

**SchemaSettingsDataScope.tsx:**
- Filter block data by user permissions
- Filter by field values
- Filter by variables
- Role-based visibility

---

## 8. COLLECTION MANAGER AND DATA SOURCE CONFIGURATION

### 8.1 Collection Management UI

**Location:** `/packages/core/client/src/collection-manager/Configuration/`

**Key Components:**
- `AddCollectionAction.tsx` - Add new collection/table
- `EditCollectionAction.tsx` - Modify collection settings
- `AddFieldAction.tsx` - Add field to collection
- `EditFieldAction.tsx` - Modify field settings
- `DeleteCollectionAction.tsx` - Remove collection
- `SyncFieldsAction.tsx` - Sync fields from database

### 8.2 Collection Configuration Flow

```
User opens Collection Manager
    ↓
Click "Add collection" button
    ↓
Choose collection template
    ├── SQL Database
    ├── API
    └── Inherit existing
    ↓
Open modal with:
  ├── Collection name
  ├── Display field
  ├── Collection title
  └── Description
    ↓
Configure fields (one or more)
    ├── Field name
    ├── Field type (interface)
    ├── Display name
    ├── Default value
    ├── Validation rules
    └── Reverse field (for associations)
    ↓
Save collection
    ↓
Collection available in blocks
```

### 8.3 Field Interface Management

**Location:** `/packages/core/client/src/data-source/collection-field-interface/`

Each field type (interface) has configuration:
- Default UI schema
- Configurable properties
- Validation rules
- Component mapping

**Available Interfaces:**
- `text` - Text input
- `number` - Number
- `date` - Date
- `time` - Time
- `datetime` - Date and time
- `select` - Single select with options
- `multipleSelect` - Multiple select
- `checkbox` - Boolean
- `attachment` - File upload
- `richText` - Rich text editor
- `email` - Email validation
- `phone` - Phone number
- `url` - URL validation
- `percent` - Percentage (0-100)
- `currency` - Currency with symbol
- `formula` - Calculated/derived field
- `lookup` - Related field lookup
- `count` - Count aggregation
- `sum` - Sum aggregation
- `avg` - Average aggregation
- `manyToOne` - Belongs to association
- `oneToMany` - Has many association
- `manyToMany` - Many-to-many association
- `subform` - Embedded form
- `subtable` - Embedded table
- `tree` - Hierarchical data

### 8.4 Data Source Management

**Location:** `/packages/core/client/src/data-source/data-source/`

**DataSourceManager:**
- Manages multiple data sources
- Supports: SQL Database (default), REST API, Custom
- Each data source has its own CollectionManager

**DataSourceManagerProvider:**
- Provides `useDataSourceManager()` hook
- Allows accessing any data source and its collections

---

## 9. ACL / PERMISSIONS CONFIGURATION

### 9.1 Permission Management UI

**Location:** `/packages/core/client/src/acl/Configuration/`

**Key Components:**
- `ConfigureCenter.tsx` - Main ACL configuration
- `RoleConfigure.tsx` - Role definition
- `RolesResourcesActions.tsx` - Role-resource-action permissions
- `MenuConfigure.tsx` - Menu visibility by role
- `PermisionProvider.tsx` - Permission context

### 9.2 Permission Hierarchy

```
ACL Configuration
├── Roles Management
│   ├── Create/Edit/Delete roles
│   └── Role description
├── Role Permissions
│   ├── Resource (Collection) selection
│   └── Action permissions
│       ├── list - View records
│       ├── create - Create record
│       ├── update - Edit record
│       ├── delete - Delete record
│       └── view - View detail
├── Role Data Scope
│   └── Filter records by:
│       ├── User field
│       ├── Relationship
│       └── Custom filters
├── Role Field Permissions
│   └── Hide/Show fields per collection
└── Menu Permissions
    └── Show/Hide menu items per role
```

### 9.3 Permission Enforcement

**ACLActionProvider:**
- Wraps actions with ACL checks
- Hides unavailable actions
- Disables buttons based on permissions
- Shows confirmation dialogs if needed

**Data Scope Application:**
- Filters automatically applied to data blocks
- User context variables available
- Time-based filtering support

---

## 10. MOBILE UI COMPONENTS

### 10.1 Mobile Detection

**Location:** `/packages/core/client/src/route-switch/antd/admin-layout/`

**Hook:** `useMobileLayout()`
- Detects mobile screen size
- Returns `isMobileLayout` boolean
- Affects: Block dragging, toolbar positioning, action modes

### 10.2 Mobile-Specific Components

**OpenModeProvider Mobile Support:**
- Property: `isMobile`
- Behavior: Modal/drawer behave differently on mobile
- Defaults to: drawer mode (full screen height)

**Mobile Toolbar Adaptations:**
- Simplified action buttons
- Touch-friendly sizes
- Vertical layout instead of horizontal
- Responsive grid columns

### 10.3 Mobile-Responsive Design

**CSS Breakpoints Used:**
- xs: < 576px
- sm: 576px - 767px
- md: 768px - 991px
- lg: 992px - 1199px
- xl: 1200px - 1599px
- xxl: >= 1600px

**Mobile Layout Adjustments:**
- Single column layout
- Full-width modals
- Simplified navigation
- Touch-optimized controls

---

## 11. COMPLETE USER JOURNEYS

### 11.1 Creating a New Page

**Step-by-Step Flow:**

1. **Navigate to Pages Module**
   - User goes to Pages section in menu
   - Sees list of existing pages
   - Clicks "Add Page" button

2. **Create Page Form**
   - Opens modal with:
     - Page title (required)
     - Page icon selection
     - Description
     - Menu position
   - User fills form and submits

3. **Page Created**
   - New blank page with empty grid
   - Page appears in menu
   - Ready for blocks to be added

4. **Page Schema Structure Created**
   ```
   Page {
     type: 'void',
     'x-component': 'Page',
     'x-settings': 'pageSettings',
     properties: {
       grid: {
         'x-component': 'Grid',
         'x-initializer': 'page:addBlock',
         properties: {}
       },
       pagePopups: {
         'x-component': 'Popups',
         properties: {}
       }
     }
   }
   ```

### 11.2 Adding Blocks to a Page

**Complete Block Addition Process:**

1. **Click Add Block Button**
   - Location: Grid toolbar (appears on hover)
   - Icon: Plus symbol
   - Shows menu with categories

2. **Select Block Type**
   ```
   User selects: Data blocks → Table
   ↓
   TableBlockInitializer component renders
   ```

3. **Select Collection**
   - DataBlockInitializer shows collection picker
   - User selects: e.g., "Orders" collection
   - Can filter by data source

4. **Create Schema**
   ```javascript
   createTableBlockUISchema({
     collectionName: 'orders',
     dataSource: 'main',
   })
   ```

5. **Generate Schema**
   The generated schema includes:
   - Table provider wrapper
   - Action bar with default actions
   - Column initializers
   - Pagination configuration
   - Row selection support

6. **Block Inserted**
   - Block appears in grid
   - Columns auto-populated from collection fields
   - Default actions available (refresh, filter, add new, etc.)

7. **Configure Block**
   - User clicks settings icon on block
   - Configuration panel opens
   - Options include:
     - Show/hide index
     - Pagination settings
     - Data scope filters
     - Linkage rules

**Code Flow:**

```typescript
// BlockInitializers.tsx defines menu
const blockInitializers = new CompatibleSchemaInitializer({
  name: 'page:addBlock',
  items: [
    {
      name: 'table',
      Component: 'TableBlockInitializer',
    },
    // ... other blocks
  ],
});

// TableBlockInitializer.tsx
export const TableBlockInitializer = (props) => {
  const { insert } = useSchemaInitializer();
  
  const createTableBlock = ({ item }) => {
    const schema = createTableBlockUISchema({
      collectionName: item.name,
      dataSource: item.dataSource,
    });
    insert(schema);
  };
  
  return <DataBlockInitializer onCreateBlockSchema={createTableBlock} />;
};
```

### 11.3 Configuring Data Sources

**Process:**

1. **Access Collection Manager**
   - Location: Admin settings
   - Users with admin role only

2. **Create Collection**
   - Click "Add collection" button
   - Choose template (SQL, API, etc.)
   - Modal opens with form:
     ```
     Collection name: [text]
     Display field: [select from fields]
     Title: [text]
     Description: [text]
     ```

3. **Add Fields**
   - In collection modal
   - Click "Add field" for each field
   - For each field:
     - Name (auto-generated or custom)
     - Type/Interface (text, number, select, etc.)
     - Default value
     - Validation rules
     - For relationships:
       - Target collection
       - Relationship type
       - Foreign key

4. **Configuration Example - Orders Table:**
   ```
   Collection: orders
   Fields:
   ├── id (auto) - Primary key
   ├── no (text) - Order number
   ├── amount (number) - Total amount
   ├── status (select) - [new, processing, shipped, delivered]
   ├── customer (m2o) → customers collection
   ├── items (o2m) → order_items collection
   ├── created_at (datetime) - Creation timestamp
   └── updated_at (datetime) - Last update
   ```

5. **Sync from Database**
   - Option: Sync existing database fields
   - Auto-detects field types
   - Matches to NocoBase interfaces
   - User confirms mappings

6. **Use in Blocks**
   - Collection now appears in block initializers
   - Can create table, form, list, details blocks
   - Fields automatically available

### 11.4 Adding Actions to Blocks

**Complete Action Addition Process:**

1. **Block with Action Bar**
   - Every data block has action bar
   - Shows toolbar with action initializer

2. **Click Add Action Button**
   - Location: Action bar or toolbar
   - Menu appears with categories:
     - Create/Update/Delete
     - View/Edit/Duplicate
     - Custom

3. **Select Action Type**
   - Example: "Add new" (create action)
   - CreateActionInitializer renders

4. **Configure Action**
   - Button title: "Create new order"
   - Button type: Primary
   - Icon: PlusOutlined
   - Open mode: Drawer (default)

5. **Create Form Popup**
   - Popup opens with form block
   - Form block contains:
     - Grid with fields initializer
     - Auto-populated fields from collection
     - Submit button (automatic)
     - Reset button (optional)

6. **Form Actions Setup**
   - Submit button automatically created
   - Form submission:
     - Validates required fields
     - Calls API with 'create' action
     - Refreshes table after creation
     - Shows success notification
     - Closes popup

**Example: Create Record Action**

```typescript
// createActionInitializer.tsx
export const CreateActionInitializer = () => {
  const schema = {
    type: 'void',
    'x-action': 'create',
    'x-acl-action': 'create',
    title: "{{t('Add new')}}",
    'x-component': 'Action',
    'x-component-props': {
      openMode: 'drawer',
      type: 'primary',
      icon: 'PlusOutlined',
    },
    properties: {
      drawer: {
        type: 'void',
        title: '{{ t("Add record") }}',
        'x-component': 'Action.Drawer',
        properties: {
          tabs: {
            type: 'void',
            'x-component': 'Tabs',
            'x-initializer': 'popup:addTab',
            properties: {
              tab1: {
                type: 'void',
                title: '{{t("Add new")}}',
                'x-component': 'Tabs.TabPane',
                properties: {
                  grid: {
                    type: 'void',
                    'x-component': 'Grid',
                    'x-initializer': 'popup:addNew:addBlock',
                    properties: {},
                  },
                },
              },
            },
          },
        },
      },
    },
  };
};
```

### 11.5 Setting Up Workflows

**Workflow Plugin Architecture:**

**Location:** `/packages/plugins/@nocobase/plugin-workflow/src/client/`

**Workflow Components:**
- `WorkflowPage.tsx` - Main workflow list
- `WorkflowCanvas.tsx` - Visual workflow builder
- `WorkflowPane.tsx` - Configuration panel
- `ExecutionPage.tsx` - Execution history viewer

**Workflow Creation Process:**

1. **Access Workflows**
   - Menu: Workflows module
   - See existing workflows

2. **Create New Workflow**
   - Click "Add workflow" button
   - Form modal:
     - Workflow title
     - Description
     - Enabled toggle

3. **Configure Trigger**
   - Select trigger type:
     - On record created
     - On record updated
     - On record deleted
     - On button click (manual)
   - Configure trigger conditions

4. **Add Instructions (Steps)**
   - Visual canvas for workflow
   - Drag instructions to canvas:
     - Collection operations (create, update, delete)
     - Conditional branches (if/else)
     - Loops
     - Manual tasks
     - Notifications
     - API requests
     - Custom code

5. **Configure Instructions**
   - Double-click to open config
   - Set parameters:
     - Collections to query/update
     - Conditions for branches
     - Data transformations
     - Notification recipients
     - Variables from trigger/previous steps

6. **Test Workflow**
   - Execute with sample data
   - Check logs
   - Verify outputs

7. **Enable Workflow**
   - Turn on toggle
   - Now active and responds to triggers

**Example Workflow:**
```
Trigger: Order created
  ↓
Branch: Is amount > 1000?
  ├── YES → Send email to manager
  │          Update order status to "review"
  └── NO → Update order status to "processing"
```

**Workflow UI Files:**
- Trigger configuration: `components/` subdirectory
- Instruction forms: `components/` subdirectory
- Canvas rendering: `WorkflowCanvas.tsx`
- Execution viewer: `ExecutionPage.tsx`

### 11.6 Managing Permissions

**Complete Permission Management Flow:**

1. **Access ACL Configuration**
   - Menu: Settings → Roles & Permissions
   - Requires admin role

2. **Create Role**
   - Click "Add role"
   - Modal form:
     - Role name
     - Role description
     - Parent role (optional, for inheritance)

3. **Configure Resource Permissions**
   - For each collection:
     - Select collection
     - Grant/deny actions:
       - `list` - View records
       - `create` - Create records
       - `update` - Edit records
       - `delete` - Delete records
       - `view` - View record detail
     - Permissions matrix shows:
       ```
       Collection | List | Create | Update | Delete | View
       ───────────┼──────┼────────┼────────┼────────┼─────
       customers  |  ✓   |   ✓    |   ✓    |   ✗    |  ✓
       orders     |  ✓   |   ✓    |   ✓    |   ✗    |  ✓
       products   |  ✓   |   ✗    |   ✗    |   ✗    |  ✓
       ```

4. **Configure Data Scope**
   - Limit visible data:
     - By user field: Show only records where `created_by = current user`
     - By relationship: Show only related records
     - By custom filter: `status in ['active', 'pending']`

5. **Configure Field Visibility**
   - Show/hide fields per role:
     - Customer: Hide salary, cost fields
     - Manager: Show all fields
     - Viewer: Show read-only fields

6. **Configure Menu Permissions**
   - Select which menu items visible to role
   - Cascading permissions for sub-items

7. **Assign Users to Role**
   - In Users management
   - User gets all permissions of assigned roles
   - Multiple roles possible

8. **Test Permissions**
   - Log in as user with role
   - Verify:
     - Only authorized collections visible
     - Unauthorized actions hidden
     - Data filtered by scope
     - Fields hidden as configured

**Permission Enforcement Code:**
```typescript
// ACLActionProvider wraps actions
<ACLActionProvider resource={collection} action="create">
  <Action>Create button</Action>
</ACLActionProvider>

// Check permissions before rendering
useResourceActionContext() // Gets available actions
```

---

## 12. KEY HOOKS AND UTILITIES

### 12.1 Schema-Related Hooks

| Hook | Purpose | Location |
|------|---------|----------|
| `useSchemaInitializer()` | Get initializer context, insert schemas | `application/schema-initializer/` |
| `useSchemaInitializerItem()` | Get current initializer item config | `application/schema-initializer/` |
| `useSchemaSettingsRender()` | Render settings panel | `application/schema-settings/` |
| `useSchemaToolbar()` | Get toolbar context | `application/schema-toolbar/` |
| `useDesignable()` | Get design mode context | `schema-component/` |
| `useFieldSchema()` | Get current field schema | `@formily/react` |
| `useForm()` | Get form instance | `@formily/react` |
| `useField()` | Get field context | `@formily/react` |

### 12.2 Data-Related Hooks

| Hook | Purpose | Location |
|------|---------|----------|
| `useCollectionManager()` | Access collections | `data-source/` |
| `useCollection()` | Get current collection | `data-source/collection/` |
| `useDataBlockProps()` | Get block data props | `data-source/` |
| `useRequest()` | API request handling | `api-client/` |
| `useResourceContext()` | Resource context | `collection-manager/` |
| `useResourceActionContext()` | Action context | `collection-manager/` |

### 12.3 UI-Related Hooks

| Hook | Purpose | Location |
|------|---------|----------|
| `useOpenModeContext()` | Get popup mode | `modules/popup/` |
| `useActionContext()` | Get action context | `schema-component/` |
| `useCompile()` | Compile templates | `schema-component/` |
| `useMobileLayout()` | Detect mobile | `route-switch/` |
| `useTranslation()` | i18n translations | `react-i18next` |

---

## 13. FILE STRUCTURE OVERVIEW

```
/packages/core/client/src/
├── application/
│   ├── schema-initializer/          # Schema initializer system
│   ├── schema-settings/             # Settings management
│   ├── schema-toolbar/              # Toolbar system
│   ├── Application.tsx              # Core app class
│   └── Plugin.tsx                   # Plugin base class
├── collection-manager/              # Collection configuration
├── data-source/                     # Data source management
├── acl/                            # Permission management
├── modules/
│   ├── actions/                    # Action buttons (create, update, delete, etc.)
│   ├── blocks/                     # Block types
│   │   ├── data-blocks/           # Table, Form, Details, List, etc.
│   │   └── filter-blocks/         # Filter forms and collapse
│   ├── fields/                    # Field type components
│   ├── page/                      # Page management
│   ├── menu/                      # Menu system
│   ├── popup/                     # Modal/drawer/page popups
│   ├── plugin-manager/            # Plugin management UI
│   ├── user-center/               # User management UI
│   └── variable/                  # Variable system
├── schema-component/               # Base schema components
├── schema-initializer/             # Initializer item components
├── schema-settings/                # Settings item components
├── schema-templates/               # Template system
├── block-provider/                 # Block context providers
├── collection-manager/             # Collection manager UI
├── record-provider/                # Record context
├── formily/                        # Formily integration
└── index.tsx                       # Root app setup
```

---

## 14. SUMMARY AND KEY TAKEAWAYS

### Core UI Components:
1. **Initializers** - Add new schema elements dynamically
2. **Designers/Toolbars** - Configure elements
3. **Settings** - Configure behavior
4. **Providers** - Supply context to components

### Schema System:
- Everything is schema-driven (ISchema from Formily)
- Schemas define component structure, props, and behavior
- Schema extensions through `x-*` properties

### Data Flow:
1. User action (click button, fill form)
2. Event handler executes
3. Schema or state updates
4. Components re-render
5. API call if needed
6. Related blocks refresh

### Extension Points:
- Register custom initializers
- Add custom settings
- Create custom block types
- Custom field interfaces
- Custom actions
- Custom permission rules

### Key Files for Different Tasks:
- **Adding block types**: `/modules/blocks/[type]/[Type]BlockInitializer.tsx`
- **Adding actions**: `/modules/actions/[action]/[Action]ActionInitializer.tsx`
- **Adding field types**: `/modules/fields/component/[Field]/[field]ComponentFieldSettings.tsx`
- **Adding settings**: `/schema-settings/SchemaSettings[Feature].tsx`
- **Configuration UI**: `/collection-manager/Configuration/[Feature]Action.tsx`

---

## Appendix: Common UI Patterns

### Pattern 1: Adding a Block to Page
```
1. Click "Add block" button
2. Select block type from menu
3. Select collection
4. Schema auto-generated and inserted
5. Block appears with default configuration
6. User can customize via settings panel
```

### Pattern 2: Adding an Action to Block
```
1. Click toolbar "Add action" button
2. Select action type
3. Configure action properties
4. Create popup/form structure
5. Action available on block
6. User can configure popup content
```

### Pattern 3: Configuring Block Data
```
1. Open block settings (gear icon)
2. Select data scope filters
3. Enable/disable columns or fields
4. Configure display options
5. Apply changes
6. Block updates with new configuration
```

### Pattern 4: Managing Permissions
```
1. Go to Roles & Permissions
2. Create or edit role
3. Grant collection-action permissions
4. Set data scope filters
5. Configure field visibility
6. Assign users to role
```

---

**Document Compiled:** November 2024
**NocoBase Version Analyzed:** v1.9.3
**Scope:** Client-side UI flows and interactions only
