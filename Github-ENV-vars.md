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



`jobs:`
  `job1:`
    `runs-on: ubuntu-latest`
    `# Map a step output to a job output`
    `outputs:`
      `output1: ${{ steps.step1.outputs.test }}`
      `output2: ${{ steps.step2.outputs.test }}`
    `steps:`
      `- id: step1`
        `run: echo "::set-output name=test::hello"`
      `- id: step2`
        `run: echo "::set-output name=test::world"`
  `job2:`
    `runs-on: ubuntu-latest`
    `needs: job1`
    `steps:`
      `- run: echo ${{needs.job1.outputs.output1}} ${{needs.job1.outputs.output2}}`





`jobs:`
  `job1:`
    `runs-on: ubuntu-latest`
    `defaults:`
      `run:`
        `shell: bash`
        `working-directory: scripts`




If a secret has not been set, the return value of an expression referencing the secret (such as ${{ secrets.SuperSecret }} in the example) will be an empty string.

`name: Run a step if a secret has been set`
`on: push`
`jobs:`
  `my-jobname:`
    `runs-on: ubuntu-latest`
    `env:`
      `super_secret: ${{ secrets.SuperSecret }}`
    `steps:`
      `- if: ${{ env.super_secret != '' }}`
        `run: echo 'This step will only run if the secret has a value set.'`
      `- if: ${{ env.super_secret == '' }}`
        `run: echo 'This step will only run if the secret does not have a value set.'`


