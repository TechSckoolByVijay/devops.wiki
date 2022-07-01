`run: |`
  `if ${COMMIT_VAR} == true; then`
    `echo "flag=true" >> $GITHUB_ENV`
    `echo "flag set to true"`
  `else`
    `echo "flag=false" >> $GITHUB_ENV`
    `echo "flag set to false"`
  `fi`



