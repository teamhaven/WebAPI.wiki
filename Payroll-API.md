### Get Project's pay rates

    GET /projects/:id/payrates

### Update Project's pay rates

    PUT /projects/:id/payrates

### Delete Project's pay rates

    DELETE /projects/:id/payrates

Deleting a Project's pay rates will exclude the Project from payroll reports.

## Project Target pay rates

Individual Project Target can have their own rates of pay which override the Project's pay rates.

### Get a Project Target's pay rates

    GET /projects/:id/targets/:tid/payrates

### Set a Project Target's pay rates

    PUT /projects/:id/targets/:tid/payrates

### Delete a Project Target's pay rates

    DELETE /projects/:id/targets/:tid/payrates

Deleting a Project Target's pay rates will revert payroll back to using the Project's rates.
