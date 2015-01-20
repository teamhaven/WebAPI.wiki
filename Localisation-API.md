The Localisation API allows for the retrieval and update of text labels used to translate TeamHaven into different languages.

    GET /api/localisation/text/:culture/:path

Lists the localised text for a set of labels.

### URL parameters
<dl>
  <dt>culture</dt>
  <dd>An ISO 639-1 language code, eg <code>en</code>for English, or <code>fr</code> for French.</dd>
  <dt>path</dt>
  <dd>Further parts of the path allow a subset of labels to be returned, eg <code>/api/localisation/text/en/CallStatus</code> will return the English translations of all labels beginning with <code>/CallStatus</code>.</dd>
</dl>

### Query String parameters
<dl>
  <dt>platform</dt>
  <dd>
      An optional platform identifier that filters the results to just those flagged as required by the given platform:
      <ul>
        <li><code>pocketpc</code> - Windows Mobile</li>
        <li><code>android</code> - Google Android</li>
        <li><code>windows8</code> - Windows RT and Windows 8</li>
        <li><code>ios</code> - Apple iOS</li>
      </ul>
  </dd>
</dl>

    PUT /api/localisation/text/:culture/:path

Sets the translated text for a specific label in a specific language. The body of the PUT is used as the translated text.