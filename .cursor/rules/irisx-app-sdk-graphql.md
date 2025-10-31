Key Points:

1. Trackunit exposes a GraphQL API with an NX executor for easy querying inside IrisX App extensions
2. GraphQL operations include queries (for reading data) and mutations (for modifying data)

3. ALWAYS use these specific commands for GraphQL development:

   - Install GraphQL tools: `npm install @trackunit/react-graphql-tools`

   - Set up GraphQL tooling: `npx nx generate @trackunit/react-graphql-tools:add-graphql --project=[project-name]`
     Where [project-name] is found in the library's project.json file (format: [subdir-name]-[extension-name] for extensions in subdirectories)

   - Generate React hooks from GraphQL queries: `npx nx run [feature-name]-[extension-name]:graphql-hooks`
     This generates React hooks from .graphql files in the src folder

4. GraphQL File Structure:

   - Create .graphql files in `libs/[feature-name]/[extension-name]/src/` directory
   - Query syntax: `query QueryName($variable: Type) { ... }`
   - Mutation syntax: `mutation MutationName($variable: Type!) { ... }`

5. React Integration:
   - Import generated hooks: `import { QueryNameDocument } from "./generated/graphql-api/graphql"`
   - Use queries: `const { data, loading, error } = useQuery(QueryNameDocument, { variables: {...} })`
   - Use mutations: `const [mutationName, { data, loading, error }] = useMutation(MutationNameDocument)`

For more information:

- Full GraphQL API guide: [Calling Trackunit GraphQL API](mdc:https:/developers.trackunit.com/docs/graphql-api)
- Apollo React Client docs for useQuery: [Apollo useQuery documentation](mdc:https:/www.apollographql.com/docs/react/data/queries)
- Apollo React Client docs for useMutation: [Apollo useMutation documentation](mdc:https:/www.apollographql.com/docs/react/data/mutations)
- GraphQL Code Generation CLI: [GraphQL Code Generator](mdc:https:/the-guild.dev/graphql/codegen)

DO NOT use generic GraphQL libraries or setup - always use the Trackunit IrisX App SDK GraphQL tooling and patterns.
