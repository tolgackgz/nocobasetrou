# NocoBase Client-Side Codebase - Key Files Reference

## Schema Initializers

### Core System
- `/packages/core/client/src/application/schema-initializer/SchemaInitializer.tsx` - Base initializer class
- `/packages/core/client/src/application/schema-initializer/SchemaInitializerManager.ts` - Central registry
- `/packages/core/client/src/application/schema-initializer/components/SchemaInitializerButton.tsx` - Rendered button
- `/packages/core/client/src/application/schema-initializer/components/SchemaInitializerActionModal.tsx` - Modal for config

### Block Initializers
- `/packages/core/client/src/modules/page/BlockInitializers.tsx` - "Add block" menu config
- `/packages/core/client/src/schema-initializer/index.ts` - All initializer exports
- `/packages/core/client/src/schema-initializer/items/DataBlockInitializer.tsx` - Base for data blocks
- `/packages/core/client/src/schema-initializer/items/BlockInitializer.tsx` - Generic block initializer

### Data Block Initializers
- `/packages/core/client/src/modules/blocks/data-blocks/table/TableBlockInitializer.tsx` - Table block
- `/packages/core/client/src/modules/blocks/data-blocks/form/FormBlockInitializer.tsx` - Create/edit form
- `/packages/core/client/src/modules/blocks/data-blocks/form/RecordFormBlockInitializer.tsx` - Record form
- `/packages/core/client/src/modules/blocks/data-blocks/details-multi/DetailsBlockInitializer.tsx` - Details with pagination
- `/packages/core/client/src/modules/blocks/data-blocks/details-single/RecordReadPrettyFormBlockInitializer.tsx` - Read-only details
- `/packages/core/client/src/modules/blocks/data-blocks/list/ListBlockInitializer.tsx` - List block
- `/packages/core/client/src/modules/blocks/data-blocks/grid-card/GridCardBlockInitializer.tsx` - Grid card block
- `/packages/core/client/src/modules/blocks/data-blocks/table-selector/TableSelectorInitializer.tsx` - Table selector

### Filter Block Initializers
- `/packages/core/client/src/modules/blocks/filter-blocks/form/FilterFormBlockInitializer.tsx` - Filter form
- `/packages/core/client/src/modules/blocks/filter-blocks/collapse/FilterCollapseBlockInitializer.tsx` - Filter collapse

### Action Initializers
- `/packages/core/client/src/modules/actions/add-new/CreateActionInitializer.tsx` - Create action
- `/packages/core/client/src/modules/actions/update-record/UpdateRecordActionInitializer.tsx` - Update action
- `/packages/core/client/src/modules/actions/delete/DestroyActionInitializer.tsx` - Delete action
- `/packages/core/client/src/modules/actions/bulk-destroy/BulkDestroyActionInitializer.tsx` - Bulk delete
- `/packages/core/client/src/modules/actions/view-edit-popup/ViewActionInitializer.tsx` - View action
- `/packages/core/client/src/modules/actions/view-edit-popup/UpdateActionInitializer.tsx` - Edit action
- `/packages/core/client/src/modules/actions/link/LinkActionInitializer.tsx` - Link action
- `/packages/core/client/src/modules/actions/refresh/RefreshActionInitializer.tsx` - Refresh action
- `/packages/core/client/src/modules/actions/filter/FilterActionInitializer.tsx` - Filter action
- `/packages/core/client/src/modules/actions/associate/AssociateActionInitializer.tsx` - Associate action

### Field Initializers
- `/packages/core/client/src/modules/fields/initializer/CollectionFieldInitializer.tsx` - Add field to collection
- `/packages/core/client/src/modules/fields/initializer/TableCollectionFieldInitializer.tsx` - Add field to table
- `/packages/core/client/src/modules/blocks/data-blocks/form/formItemInitializers.tsx` - Form field types
- `/packages/core/client/src/modules/blocks/data-blocks/details-single/ReadPrettyFormItemInitializers.tsx` - Read-only field types

---

## Page Designers and Builders

### Core Design System
- `/packages/core/client/src/schema-settings/GeneralSchemaDesigner.tsx` - Main designer component
- `/packages/core/client/src/modules/blocks/BlockSchemaToolbar.tsx` - Block toolbar
- `/packages/core/client/src/modules/actions/ActionSchemaToolbar.tsx` - Action toolbar
- `/packages/core/client/src/modules/blocks/data-blocks/form/FormItemSchemaToolbar.tsx` - Form item toolbar
- `/packages/core/client/src/modules/blocks/data-blocks/table/TableColumnSchemaToolbar.tsx` - Column toolbar

---

## Form Builders and Field Types

### Form Block Schemas
- `/packages/core/client/src/modules/blocks/data-blocks/form/createCreateFormBlockUISchema.ts` - Create form schema
- `/packages/core/client/src/modules/blocks/data-blocks/form/createEditFormBlockUISchema.ts` - Edit form schema

### Form Configuration
- `/packages/core/client/src/modules/blocks/data-blocks/form/createFormBlockSettings.tsx` - Create form settings
- `/packages/core/client/src/modules/blocks/data-blocks/form/editFormBlockSettings.ts` - Edit form settings
- `/packages/core/client/src/block-provider/FormBlockProvider.tsx` - Form block context provider
- `/packages/core/client/src/block-provider/FilterFormBlockProvider.tsx` - Filter form context provider

### Field Type Settings
- `/packages/core/client/src/modules/fields/component/Input/inputComponentSettings.tsx` - Text input
- `/packages/core/client/src/modules/fields/component/InputNumber/inputNumberComponentFieldSettings.tsx` - Number
- `/packages/core/client/src/modules/fields/component/DatePicker/datePickerComponentFieldSettings.tsx` - Date
- `/packages/core/client/src/modules/fields/component/TimePicker/timePickerComponentFieldSettings.tsx` - Time
- `/packages/core/client/src/modules/fields/component/Select/selectComponentFieldSettings.tsx` - Select dropdown
- `/packages/core/client/src/modules/fields/component/Tag/tagComponentFieldSettings.tsx` - Tag field
- `/packages/core/client/src/modules/fields/component/FileManager/fileManagerComponentFieldSettings.tsx` - File upload
- `/packages/core/client/src/modules/fields/component/RichText/richTextSettings.tsx` - Rich text editor
- `/packages/core/client/src/modules/fields/component/Markdown/markdownSettings.tsx` - Markdown editor
- `/packages/core/client/src/modules/fields/component/Picker/recordPickerComponentFieldSettings.tsx` - Record picker
- `/packages/core/client/src/modules/fields/component/Nester/subformComponentFieldSettings.tsx` - Sub-form
- `/packages/core/client/src/modules/fields/component/SubTable/subTablePopoverComponentFieldSettings.tsx` - Sub-table

### Field Collection Mapping
- `/packages/core/client/src/data-source/collection-fields-to-initializer-items/CollectionFieldsToFormInitializerItems.tsx` - Map fields to form
- `/packages/core/client/src/data-source/collection-fields-to-initializer-items/CollectionFieldsToTableInitializerItems.tsx` - Map fields to table

---

## Block Types

### Block Schemas
- `/packages/core/client/src/modules/blocks/data-blocks/table/createTableBlockUISchema.ts` - Table block
- `/packages/core/client/src/modules/blocks/data-blocks/list/createListBlockUISchema.ts` - List block
- `/packages/core/client/src/modules/blocks/data-blocks/grid-card/createGridCardBlockUISchema.ts` - Grid card block
- `/packages/core/client/src/modules/blocks/filter-blocks/form/createFilterFormBlockSchema.ts` - Filter form
- `/packages/core/client/src/modules/blocks/filter-blocks/collapse/createFilterCollapseBlockSchema.ts` - Filter collapse
- `/packages/core/client/src/modules/blocks/data-blocks/table-selector/createTableSelectorUISchema.ts` - Table selector

### Block Settings
- `/packages/core/client/src/modules/blocks/data-blocks/table/tableBlockSettings.tsx` - Table settings
- `/packages/core/client/src/modules/blocks/data-blocks/table/tableColumnSettings.tsx` - Column settings
- `/packages/core/client/src/modules/blocks/data-blocks/form/createFormBlockSettings.tsx` - Create form settings
- `/packages/core/client/src/modules/blocks/data-blocks/list/listBlockSettings.ts` - List settings
- `/packages/core/client/src/modules/blocks/data-blocks/grid-card/gridCardBlockSettings.ts` - Grid card settings
- `/packages/core/client/src/modules/blocks/data-blocks/details-single/detailsBlockSettings.ts` - Details settings
- `/packages/core/client/src/modules/blocks/filter-blocks/form/filterFormBlockSettings.ts` - Filter form settings

### Block Providers
- `/packages/core/client/src/block-provider/TableBlockProvider.tsx` - Table context provider
- `/packages/core/client/src/block-provider/FormBlockProvider.tsx` - Form context provider
- `/packages/core/client/src/block-provider/DetailsBlockProvider.tsx` - Details context provider
- `/packages/core/client/src/block-provider/FilterFormBlockProvider.tsx` - Filter form context provider
- `/packages/core/client/src/block-provider/TableSelectorProvider.tsx` - Table selector context provider

---

## Action Buttons and Handlers

### Action Components
- `/packages/core/client/src/schema-component/antd/action/Action.tsx` - Base action component
- `/packages/core/client/src/schema-component/antd/action/Action.Modal.tsx` - Modal action
- `/packages/core/client/src/schema-component/antd/action/Action.Drawer.tsx` - Drawer action
- `/packages/core/client/src/schema-component/antd/action/Action.Page.tsx` - Page action
- `/packages/core/client/src/schema-component/antd/action/Action.Link.tsx` - Link action
- `/packages/core/client/src/schema-component/antd/action/Action.Container.tsx` - Action container

### Action Settings (Configuration)
- `/packages/core/client/src/modules/actions/add-new/addNewActionSettings.tsx` - Create settings
- `/packages/core/client/src/modules/actions/view-edit-popup/editActionSettings.tsx` - Edit settings
- `/packages/core/client/src/modules/actions/view-edit-popup/viewActionSettings.tsx` - View settings
- `/packages/core/client/src/modules/actions/delete/deleteActionSettings.tsx` - Delete settings
- `/packages/core/client/src/modules/actions/bulk-destroy/bulkDeleteActionSettings.tsx` - Bulk delete settings
- `/packages/core/client/src/modules/actions/link/customizeLinkActionSettings.tsx` - Link settings
- `/packages/core/client/src/modules/actions/refresh/refreshActionSettings.tsx` - Refresh settings
- `/packages/core/client/src/modules/actions/filter/filterActionSettings.tsx` - Filter settings
- `/packages/core/client/src/modules/actions/associate/associateActionSettings.tsx` - Associate settings

### Action Handlers
- `/packages/core/client/src/schema-component/antd/action/Action.Designer.tsx` - Action designer (configure button)

---

## Modal Dialogs and Popups

### Popup Management
- `/packages/core/client/src/modules/popup/OpenModeProvider.tsx` - Manages default open mode
- `/packages/core/client/src/modules/popup/PopupContextProvider.tsx` - Manages popup visibility
- `/packages/core/client/src/schema-component/antd/action/Action.Modal.tsx` - Modal component
- `/packages/core/client/src/schema-component/antd/action/Action.Drawer.tsx` - Drawer component
- `/packages/core/client/src/schema-component/antd/action/Action.Page.tsx` - Page component

### Popup Content Structure
- `/packages/core/client/src/modules/actions/add-new/createFormBlockInitializers.tsx` - Form in create modal
- `/packages/core/client/src/modules/actions/view-edit-popup/RecordFormBlockInitializers.tsx` - Form in edit modal
- `/packages/core/client/src/modules/actions/view-edit-popup/ViewActionInitializer.tsx` - View modal content

---

## Settings Panels and Configuration UIs

### Schema Settings System
- `/packages/core/client/src/application/schema-settings/SchemaSettings.tsx` - Settings class
- `/packages/core/client/src/application/schema-settings/SchemaSettingsManager.tsx` - Settings registry
- `/packages/core/client/src/application/schema-settings/components/SchemaSettingsDropdown.tsx` - Settings dropdown

### Common Settings Items
- `/packages/core/client/src/application/schema-settings/utils/createModalSettingsItem.tsx` - Modal settings
- `/packages/core/client/src/application/schema-settings/utils/createSelectSettingsItem.tsx` - Select settings
- `/packages/core/client/src/application/schema-settings/utils/createSwitchSettingsItem.tsx` - Switch settings
- `/packages/core/client/src/application/schema-settings/utils/createTextSettingsItem.tsx` - Text settings

### Specialized Settings
- `/packages/core/client/src/schema-settings/SchemaSettingsDataScope.tsx` - Data scope/filtering
- `/packages/core/client/src/schema-settings/SchemaSettingsTemplate.tsx` - Template selection
- `/packages/core/client/src/schema-settings/LinkageRules/index.tsx` - Conditional visibility
- `/packages/core/client/src/schema-settings/GeneralSchemaDesigner.tsx` - Main designer
- `/packages/core/client/src/schema-settings/EnableChildCollections/index.tsx` - Enable child operations

---

## Collection Manager and Data Source Configuration

### Collection Management
- `/packages/core/client/src/collection-manager/Configuration/AddCollectionAction.tsx` - Create collection
- `/packages/core/client/src/collection-manager/Configuration/EditCollectionAction.tsx` - Edit collection
- `/packages/core/client/src/collection-manager/Configuration/DeleteCollectionAction.tsx` - Delete collection
- `/packages/core/client/src/collection-manager/Configuration/AddFieldAction.tsx` - Add field
- `/packages/core/client/src/collection-manager/Configuration/EditFieldAction.tsx` - Edit field
- `/packages/core/client/src/collection-manager/Configuration/SyncFieldsAction.tsx` - Sync fields from DB

### Data Source Management
- `/packages/core/client/src/data-source/data-source/DataSourceManagerProvider.tsx` - Data source context
- `/packages/core/client/src/data-source/data-source/DataSourceProvider.tsx` - Individual data source context
- `/packages/core/client/src/data-source/collection/CollectionManager.ts` - Collection registry per data source

### Field Interfaces
- `/packages/core/client/src/data-source/collection-field-interface/CollectionFieldInterfaceManager.ts` - Field type registry
- `/packages/core/client/src/data-source/collection-field-interface/CollectionFieldInterface.ts` - Base field interface

---

## ACL / Permissions Configuration

### Permission Management UI
- `/packages/core/client/src/acl/Configuration/ConfigureCenter.tsx` - Main ACL config
- `/packages/core/client/src/acl/Configuration/RoleConfigure.tsx` - Role configuration
- `/packages/core/client/src/acl/Configuration/RolesResourcesActions.tsx` - Role-resource-action matrix
- `/packages/core/client/src/acl/Configuration/MenuConfigure.tsx` - Menu visibility by role
- `/packages/core/client/src/acl/Configuration/PermisionProvider.tsx` - Permission context

### Permission Enforcement
- `/packages/core/client/src/acl/ACLProvider.tsx` - ACL context provider
- `/packages/core/client/src/schema-component/antd/action/ACLActionProvider.tsx` - Action ACL wrapper
- `/packages/core/client/src/acl/Configuration/ScopeSelect.tsx` - Data scope configuration

---

## Mobile UI Components

### Mobile Detection and Adaptation
- `/packages/core/client/src/route-switch/antd/admin-layout/` - Mobile layout detection
- `/packages/core/client/src/modules/popup/OpenModeProvider.tsx` - Mobile popup handling (isMobile prop)
- `/packages/core/client/src/modules/blocks/BlockSchemaToolbar.tsx` - Mobile toolbar (useMobileLayout)

---

## Complete User Journey Examples

### Page Creation
- `/packages/core/client/src/modules/page/BlockInitializers.tsx` - Block menu for page
- Page management through menu system (admin settings)

### Block Addition
- `/packages/core/client/src/schema-initializer/index.ts` - Block initializer setup
- Block providers for each type
- Block schema generators

### Action Configuration
- Action initializers in `/packages/core/client/src/modules/actions/*/`
- Action settings files for configuration

### Workflow Setup
- `/packages/plugins/@nocobase/plugin-workflow/src/client/` - Workflow plugin
- Canvas, pane, and execution components

### Permission Management
- `/packages/core/client/src/acl/Configuration/` - ACL configuration components

---

## Testing Files (E2E and Unit Tests)

### Block Tests
- `/packages/core/client/src/modules/blocks/data-blocks/table/__e2e__/` - Table block tests
- `/packages/core/client/src/modules/blocks/data-blocks/form/__e2e__/` - Form block tests
- `/packages/core/client/src/modules/blocks/filter-blocks/__e2e__/` - Filter block tests

### Action Tests
- `/packages/core/client/src/modules/actions/__e2e__/` - Action tests

### Schema Tests
- `/packages/core/client/src/application/__tests__/schema-initializer/` - Initializer tests
- `/packages/core/client/src/application/__tests__/schema-settings/` - Settings tests

---

## Key Hooks Reference

### Schema System Hooks
- `useSchemaInitializer()` - Get initializer context
- `useSchemaInitializerItem()` - Get initializer item config
- `useSchemaSettingsRender()` - Render settings
- `useSchemaToolbar()` - Get toolbar context
- `useDesignable()` - Get design mode context

### Data Hooks
- `useCollectionManager()` - Access collections
- `useCollection()` - Get current collection
- `useDataBlockProps()` - Get block data props
- `useRequest()` - API requests

### UI Hooks
- `useOpenModeContext()` - Get popup mode
- `useActionContext()` - Get action context
- `useCompile()` - Template compilation
- `useMobileLayout()` - Mobile detection
- `useTranslation()` - i18n

---

## Summary Statistics

- **Total Schema Initializers:** 30+
- **Block Types:** 7 (Table, Form, Details, List, Grid Card, Filter Form, Filter Collapse)
- **Field Types:** 25+
- **Action Types:** 15+
- **Block Providers:** 5
- **Settings Components:** 20+
- **Designer Components:** 15+

---

**Document Created:** November 2024
**Analysis Scope:** Client-side UI architecture
**Coverage:** Very thorough - All major UI components and user journeys documented
