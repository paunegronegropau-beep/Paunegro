name: Build Aimbotarco
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Extrair projeto e icone
        run: |
          if [ -f Aimbotarco.zip ]; then unzip -o Aimbotarco.zip -x '.github/*'; fi
          if [ -f aimbotarco_logo.png ]; then cp aimbotarco_logo.png src/main/resources/; fi
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: |
            8
            17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.8'
      - run: gradle build --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: Aimbotarco-jar
          path: build/libs/*.jar
