# Developer Best Practices

Contents

* [Self Links, Names, and IDs](#self-links-names-and-ids)
* [Default values](#default-values)
  * [Defaults that aren't returned by the API](#defaults-that-arent-returned-by-the-api)
  * [Optional+Computed lists of objects](#optionalcomputed-lists-of-objects)
* [Tests](#tests)
  * [Acceptance Tests](#acceptance-tests)
    * [Test Checks](#test-checks)
      * [ImportStateVerifyIgnore](#importstateverifyignore)
      * [ImportStateId / ImportStateIdPrefix](#importstateid--importstateidprefix)
      * [Computed Fields](#computed-fields)
  * [Sweepers](#sweepers)
  * [Unit Tests](#unit-tests)
* [Fine-grained resources](#fine-grained-resources)
* [Validation](#validation)
  * [Plan-time validation](#plan-time-validation)
  * [Apply-time validation](#apply-time-validation)

## Self Links, Names, and IDs

Resources in GCP often reference other resources. For example, creating a `subnetwork` requires specifying a `network` that it belongs to. There are three ways that this reference may occur:

* **ID**: A resource's ID should be something that can be used to reference this resource from a different one. For example, a `subnetwork` should be able to reference a `network` by specifying `network = google_compute_network.foo.id`. In past versions of the provider, we treated the ID as an implementation detail and preferred our users not depend on it. Starting in version 3.0.0, we have reversed that stance and now prefer that the ID field be in a format such that other resources can reference it. This also corresponds to the [Resource names AIP](https://aip.dev/122).
* **name**: Newer GCP APIs tend to use the full [Resource name](https://aip.dev/122) in the `name` field. To make it easier on our users, TPG resources that correspond to these APIs should accept a short name (the resource ID as defined in the AIP) in the `name` field if that field is settable. Examples and tests should not have resources referencing the `name` field of a different resource; they should use the `id` instead (unless a resource only accepts a reference to the short name, which is rare but does occur).
* **self_link**: Many older GCP APIs only accept and return a short name in their `name` field, and return the full resource path (the name as defined in the AIP) in the self_link field. Referencing these resources either by `id` or `self_link` is acceptable, and should be chosen in examples/tests based on consistency with the rest of the example or test. For new resources, referencing the `id` field is preferred. Some resources that do not have a `self_link` field in their GCP API have one in their Terraform representation, such as [`google_kms_crypto_key`](https://www.terraform.io/docs/providers/google/d/google_kms_crypto_key.html). This is legacy behavior and should be avoided for new resources.

## Default values

We have three options for how to handle fields that have default values that are returned by the API:

* **Set a default value in the schema**: This allows users to see in their `terraform plan` exactly what will be created, and thus is the preferred option when possible. As of now, [lists, sets, and nested objects cannot use schema-side defaults](https://github.com/hashicorp/terraform-plugin-sdk/issues/142) (though primitive fields within nested objects can). Using this does mean that our resource code gets out-of-date when API-side defaults change, but it also means that we get to control when they change on the resource.
* **Set the field as Optional+Computed**: This is handy when a field, if unset, will have a value returned by the API, but we don't know what that value is. This option is also necessary for data types that can't use schema-side defaults.
* **Make the field required**: If setting a default for a field would mean that it is possible for a user to set an empty block, we should instead make the field required, even if it isn't required by the API.

### Defaults that aren't returned by the API

Some resources have fields that when set to their default value are not returned by the API. If a field has a default that is set in the schema, but the API does not return it when set to that value, make sure it gets set in state by using the [default_if_empty](https://github.com/GoogleCloudPlatform/magic-modules/blob/master/templates/terraform/custom_flatten/default_if_empty.erb) flattener for generated resources (and something similar for hand-written ones).

### Optional+Computed lists of objects

Setting a list of objects as Optional+Computed means that if the object is not set in a user's config, it will be seen as "Computed", and not show a diff. This means that for an Optional+Computed list of objects, it is impossible for a user to explicitly state that the list should be empty. Setting `schema.SchemaConfigModeAttr` on the list makes this [possible](https://www.terraform.io/docs/configuration/attr-as-blocks.html), but is considered legacy behavior that should be [avoided](https://github.com/terraform-providers/terraform-provider-google/issues/3491) when possible.

## Tests

### Acceptance Tests

All resources must have acceptance tests. One common pattern is as follows:

* `TestAcc[ResourceName]_basic`: This test should be the simplest possible test for this resource, and will generally set only required fields on the resource.
* `TestAcc[ResourceName]_full`: This test should set as many fields as possible on the resource.
* `TestAcc[ResourceName]_update`: This test will have a `TestStep` to create the resource and another to update it.

Every field that can be set on the resource should be set in at least one test, and every field that can be updated on the resource should be updated in at least one test. A single test may test setting/updating many fields; this approach is recommended to cut down on total test time. Because APIs have different behavior for setting empty values (whether it means to not update the field or to update it to empty), it is helpful to test that fields can be updated to their zero value.

Resources that are generated by Magic Modules will have tests that match the examples in the documentation. Because of this, it is also useful to have tests that correspond to common usage patterns of the resource.

#### Test Checks

Nearly every resource in the provider supports import, and so we can check that a resource was successfully created using `ImportState` and `ImportStateVerify` checks. These tests work in the following manner:

* In the `Config` step, a resource is created and its representation is written to state.
* In the `ImportState` step, `terraform import` is run (using the resource's `id` attribute as the import id), and that result is written to a separate state.
* `ImportStateVerify` checks that the two states are exactly the same

Import-style tests mean that we don't have to check attributes individually on the resource, nor do we need custom logic to call an API and determine whether a resource exists. This manner of testing is expected for all resources except in exceptional circumstances.

##### ImportStateVerifyIgnore

Not all attributes on a resource are returned from a resource's GET call, and thus can't be imported. For example, secrets are often returned as empty, and we sometimes add virtual fields to a resource that are not part of its API to control behavior. In these circumstances, the field can be ignored in the test using `ImportStateVerifyIgnore`. This is also useful for fields that have [DiffSuppressFuncs](https://github.com/hashicorp/terraform-plugin-sdk/issues/103) that can't be worked around by providing a different value in the test.

##### ImportStateId / ImportStateIdPrefix

Not all resources have an `id` that can be used as the import id. In these cases, it is best to attempt to make it possible to import the resource using its `id`, but if that doesn't make sense or makes for a bad UX, the import id can be specified in the test using `ImportStateId` or `ImportStateIdPrefix`. These fields are also useful to set to test that a resource can be imported with multiple different formats.

##### Computed Fields

Computed fields will always match between the two states that are compared, so import tests don't check that the value is set to an expected value (or set, period). To test computed fields, use the `resource.TestCheckResourceAttr` family of checks.

### Sweepers

Certain circumstances (panics, failed deletes, etc.) will leave behind dangling resources. These are bad: they often cost money to keep present and they often lead to quota failures in future test runs. Sweepers run before and after every test suite run in CI, and are used to delete all resources of a given type from the test project. Sweepers can be added in the tests for a given resource by adding an `init()` function that contains a call to `resource.AddTestSweepers(...)`. Sweepers should be added when possible.

### Unit Tests

For the majority of our resources, the acceptance tests are sufficient for testing. However, some resources use utility functions or have more complicated business logic (such as `CustomizeDiff`s). These functions should be unit tested.

## Fine-grained resources

Fine-grained resources are Terraform resources that are nested objects in other resources in their API representation. Generally, fine-grained resources are created because of user demand, though there are some patterns that make it likely that a resource should be fine-grained:

* `add[Field]` / `delete[Field]` methods on the parent resource
* Lists of objects that should not be authoritative (for example, having multiple `google_project_service` resources instead of a single `google_project_services` resource because entries can be added to the list of enabled APIs out-of-band)
* Scenarios where a part of a resource might be modified by a different team than the team that created the resource

In general, whether or not to make a separate fine-grained resource for a nested object is subjective.

## Validation

There are two places where a user's config might be validated by the provider: plan-time and apply-time.

### Plan-time validation

Plan-time validation is accomplished through various fields on the field schema, such as `ValidateFunc`, `[Min|Max]Items`, `ConflictsWith`, `AtLeastOneOf`, and `ExactlyOneOf`, as well as `CustomizeDiff` on the resource as a whole. These functions give our users confidence that their plans will succeed, and thus are generally good to have when possible.

However, plan-time validation can sometimes bite our users, such as in cases where the API accepts new values that it didn't before (increasing the max length of a string, adding a new enum value, increasing the number of elements in a list, etc.) In these cases, users have to wait for new versions of the provider to be released that relax these validations, even though their configs should succeed. When adding validations, some judgment should be applied to decide whether that validation is likely to need to change in the future.

### Apply-time validation

Apply-time validation happens as business logic inside of a resource's CRUD methods. Because a bad config value would likely cause a 400 level error from the API anyway, these rarely add value and should generally be avoided. They should only be added when a plan-time validation is somehow impossible and the API provides an error message that is confusing or nonexistent.