# References

1. [Admin Videos](https://github.com/ps-resources/es-offerings-assets/discussions/21)

# Labs

## Actions

1. need to allow action:
![image](https://github.com/user-attachments/assets/771c01b6-1127-47a8-bf2c-561dd7167e36)
1. [here](https://github.com/enterprises/DevOpsABCs/settings/actions)
![image](https://github.com/user-attachments/assets/1b9187af-da59-4735-b38f-650fa3e37099)

## Branch Protection Ruleset

1. can export
```JSON
{
  "id": 5552413,
  "name": "main branch protection ruleset",
  "target": "branch",
  "source_type": "Repository",
  "source": "devopsabcs-engineering/gh-abcs-admin-emmanuelknafo",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "exclude": [],
      "include": [
        "refs/heads/main*"
      ]
    }
  },
  "rules": [
    {
      "type": "deletion"
    },
    {
      "type": "non_fast_forward"
    },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 1,
        "dismiss_stale_reviews_on_push": false,
        "require_code_owner_review": true,
        "require_last_push_approval": false,
        "required_review_thread_resolution": true,
        "automatic_copilot_code_review_enabled": false,
        "allowed_merge_methods": [
          "merge",
          "squash",
          "rebase"
        ]
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "do_not_enforce_on_create": false,
        "required_status_checks": [
          {
            "context": "build",
            "integration_id": 15368
          }
        ]
      }
    }
  ],
  "bypass_actors": [
    {
      "actor_id": null,
      "actor_type": "EnterpriseOwner",
      "bypass_mode": "always"
    },
    {
      "actor_id": null,
      "actor_type": "OrganizationAdmin",
      "bypass_mode": "always"
    },
    {
      "actor_id": 5,
      "actor_type": "RepositoryRole",
      "bypass_mode": "always"
    }
  ]
}
```


