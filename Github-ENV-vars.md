You can make an environment variable available to any subsequent steps in a workflow job by defining or updating the environment variable and writing this to the GITHUB_ENV environment file. The step that creates or updates the environment variable does not have access to the new value, but all subsequent steps in a job will have access. The names of environment variables are case-sensitive, and you can include punctuation. For more information, see "[Environment variables](https://docs.github.com/en/actions/learn-github-actions/environment-variables)."

Example
YAML
`steps:
`
  `- name: Set the value
`
    `id: step_one
`
    `run: |
`
      `echo "action_state=yellow" >> $GITHUB_ENV
`
  `- name: Use the value
`
    `id: step_two
`
    `run: |
`
      `echo "${{ env.action_state }}" # This will output 'yellow'`