```
type User {
    id: String
    firstName: String
    lastName: String
    email: String
    projects: [Project]
  }

  type Project {
    id: String
    title: String
    created: Int
    owners: [User]
    sections: [Section]
  }

  type Section {
    id: String
    title: String
    projectId: String
    index: int
    tasks: [Task]
  }

  type Task {
    id: String
    title: String
    description: String
    created: Int
    due: Int
    owners: [User]
    sectionId: String
  }

  # the schema allows the following query:
  type Query {
    #WIP
  }

  # this schema allows the following mutation:
  type Mutation {
    #WIP
  }

```