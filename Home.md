`# Delete old workspace`
`rm -r ${workspace}`

`# Copy settings to workspace`
`workspace_settings_folder="${workspace}/.metadata/.plugins/org.eclipse.core.runtime/.settings"`
`mkdir -p "${workspace_settings_folder}"`
`cp -f "${git_bp}"/utilities/build/preferences/* "${workspace_settings_folder}"`

`# Import projects to workspace`
`import_cmd=""`
`for PROJECT in $(ls -1 "${git_bp}"/src); do `
  `if [ "$PROJECT" != "org.antlr_2.7.2" ] && [ "$PROJECT" != "README.md" ]; then`
    `import_cmd+=" -import ${git_bp}/src/$PROJECT "`
  `fi`
`done`
`echo "Importing projects."`
`${bphomedir}/eclipse/eclipse ${eclipse_args} ${import_cmd} -data "${workspace}"`

`# Perform a clean of the projects using maven`
`echo "Clean projects using maven"`
`cd /path/to/maven`
`mvn clean`

`# Execute the pre build step`
`echo "Pre build"`
`cd /path/to/bridgepoint`
`#./CLI.sh Build -project -prebuildOnly`
`for PROJECT in $(ls -1 "${git_bp}"/src); do `
  `if [ "$PROJECT" != "org.antlr_2.7.2" ] && [ "$PROJECT" != "README.md" ]; then`
    `./CLI.sh Build -project $PROJECT -prebuildOnly`
  `fi`
`done`

`# Start maven build`
`echo "Start maven build"`
`cd /path/to/maven`
`mvn verify`