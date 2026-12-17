<h2 id="publications">Publications</h2>

{% assign first_author_count = 0 %}
{% assign corresponding_count = 0 %}
{% assign collaboration_count = 0 %}

{% for link in site.data.publications.main %}

  {% comment %}
    Remove HTML tags such as <strong> and <sup>,
    then remove spaces for more robust matching.
  {% endcomment %}
  {% assign plain_authors = link.authors | strip_html | strip %}
  {% assign compact_authors = plain_authors | remove: " " %}

  {% comment %}
    Extract the first listed author and remove role symbols.
  {% endcomment %}
  {% assign first_author_name = plain_authors | split: "," | first | strip %}
  {% assign normalized_first_author_name = first_author_name
    | remove: " "
    | remove: "+"
    | remove: "*"
  %}

  {% assign is_first_author = false %}
  {% assign is_corresponding = false %}

  {% comment %}
    First-author conditions:
    1. Rui Sheng is the first listed author;
    2. Rui Sheng has a + symbol, indicating co-first authorship.
  {% endcomment %}
  {% if normalized_first_author_name == "RuiSheng" %}
    {% assign is_first_author = true %}
  {% elsif compact_authors contains "RuiSheng+" %}
    {% assign is_first_author = true %}
  {% endif %}

  {% comment %}
    Corresponding-author conditions:
    1. Rui Sheng has a * symbol;
    2. The conference field contains "Corresponding Author".
  {% endcomment %}
  {% if compact_authors contains "RuiSheng*" or link.conference contains "Corresponding Author" %}
    {% assign is_corresponding = true %}
  {% endif %}

  {% comment %}
    A first-author paper takes priority if it is also corresponding-author.
  {% endcomment %}
  {% if is_first_author %}
    {% assign first_author_count = first_author_count | plus: 1 %}
  {% elsif is_corresponding %}
    {% assign corresponding_count = corresponding_count | plus: 1 %}
  {% else %}
    {% assign collaboration_count = collaboration_count | plus: 1 %}
  {% endif %}

{% endfor %}


<div class="publication-filter" role="group" aria-label="Filter publications">
  <button
    type="button"
    class="publication-filter-button is-active"
    data-publication-filter="all"
    aria-pressed="true">
    All ({{ site.data.publications.main | size }})
  </button>

  <button
    type="button"
    class="publication-filter-button"
    data-publication-filter="first-author"
    aria-pressed="false">
    First-author ({{ first_author_count }})
  </button>

  <button
    type="button"
    class="publication-filter-button"
    data-publication-filter="corresponding"
    aria-pressed="false">
    Corresponding ({{ corresponding_count }})
  </button>

  <button
    type="button"
    class="publication-filter-button"
    data-publication-filter="collaboration"
    aria-pressed="false">
    Collaborative ({{ collaboration_count }})
  </button>
</div>


<div class="publications">
  <ol class="bibliography" id="publication-list">

    {% for link in site.data.publications.main %}

      {% assign plain_authors = link.authors | strip_html | strip %}
      {% assign compact_authors = plain_authors | remove: " " %}

      {% assign first_author_name = plain_authors | split: "," | first | strip %}
      {% assign normalized_first_author_name = first_author_name
        | remove: " "
        | remove: "+"
        | remove: "*"
      %}

      {% assign is_first_author = false %}
      {% assign is_corresponding = false %}

      {% if normalized_first_author_name == "RuiSheng" %}
        {% assign is_first_author = true %}
      {% elsif compact_authors contains "RuiSheng+" %}
        {% assign is_first_author = true %}
      {% endif %}

      {% if compact_authors contains "RuiSheng*" or link.conference contains "Corresponding Author" %}
        {% assign is_corresponding = true %}
      {% endif %}

      {% assign paper_role = "collaboration" %}

      {% if is_first_author %}
        {% assign paper_role = "first-author" %}
      {% elsif is_corresponding %}
        {% assign paper_role = "corresponding" %}
      {% endif %}


      <li class="publication-item" data-paper-role="{{ paper_role }}">
        <div class="pub-row">

          <div
            class="col-sm-3 abbr"
            style="position: relative; padding-right: 15px; padding-left: 15px;">

            {% if link.image %}
              <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" style="width=100;height=40%">
            {% endif %}

            {% if link.conference_short %}
              <abbr class="badge">{{ link.conference_short }}</abbr>
            {% endif %}

          </div>


          <div
            class="col-sm-9"
            style="position: relative; padding-right: 15px; padding-left: 20px;">

            <div class="title">
              <a href="{{ link.pdf }}">{{ link.title }}</a>
            </div>

            <div class="author">
              {{ link.authors }}
            </div>

            {% assign emphasized_conference = link.conference
              | replace:
                "Corresponding Author",
                "<span class='corresponding-label'>Corresponding Author</span>"
            %}

            <div class="periodical">
              <em>{{ emphasized_conference }}</em>
            </div>


            <div class="links publication-links" aria-label="Publication resources">

              {% if link.pdf %}
                <a
                  href="{{ link.pdf }}"
                  class="resource-link resource-link--pdf"
                  target="_blank"
                  rel="noopener noreferrer">
                  <i class="far fa-file-pdf" aria-hidden="true"></i>
                  <span>PDF</span>
                </a>
              {% endif %}

              {% if link.code %}
                <a
                  href="{{ link.code }}"
                  class="resource-link resource-link--code"
                  target="_blank"
                  rel="noopener noreferrer">
                  <i class="fab fa-github" aria-hidden="true"></i>
                  <span>Code</span>
                </a>
              {% endif %}

              {% if link.page %}
                <a
                  href="{{ link.page }}"
                  class="resource-link resource-link--project"
                  target="_blank"
                  rel="noopener noreferrer">
                  <i class="fas fa-globe" aria-hidden="true"></i>
                  <span>Project Page</span>
                </a>
              {% endif %}

              {% if link.data_site %}
                <a
                  href="{{ link.data_site }}"
                  class="resource-link resource-link--data"
                  target="_blank"
                  rel="noopener noreferrer">
                  <i class="fas fa-database" aria-hidden="true"></i>
                  <span>Data Site</span>
                </a>
              {% endif %}

              {% if link.demo %}
                <a
                  href="{{ link.demo }}"
                  class="resource-link resource-link--demo"
                  target="_blank"
                  rel="noopener noreferrer">
                  <i class="fas fa-play" aria-hidden="true"></i>
                  <span>Demo</span>
                </a>
              {% endif %}

              {% if link.bibtex %}
                <a
                  href="{{ link.bibtex }}"
                  class="resource-link resource-link--bibtex"
                  target="_blank"
                  rel="noopener noreferrer">
                  <i class="fas fa-quote-right" aria-hidden="true"></i>
                  <span>BibTeX</span>
                </a>
              {% endif %}

              {% comment %}
                Optional custom resources. Example:
                resources:
                  - label: Slides
                    url: https://example.com/slides
                    kind: slides

                Supported visual kinds include project, code, data, demo,
                video, slides, poster, model, and bibtex. Any other value
                uses the neutral default style.
              {% endcomment %}
              {% for resource in link.resources %}
                {% assign resource_kind = resource.kind | default: "default" %}
                <a
                  href="{{ resource.url }}"
                  class="resource-link resource-link--{{ resource_kind }}"
                  target="_blank"
                  rel="noopener noreferrer">
                  {% case resource_kind %}
                    {% when "project" %}
                      <i class="fas fa-globe" aria-hidden="true"></i>
                    {% when "code" %}
                      <i class="fab fa-github" aria-hidden="true"></i>
                    {% when "data" %}
                      <i class="fas fa-database" aria-hidden="true"></i>
                    {% when "demo" %}
                      <i class="fas fa-play" aria-hidden="true"></i>
                    {% when "video" %}
                      <i class="fas fa-video" aria-hidden="true"></i>
                    {% when "slides" %}
                      <i class="fas fa-chalkboard" aria-hidden="true"></i>
                    {% when "poster" %}
                      <i class="far fa-image" aria-hidden="true"></i>
                    {% when "model" %}
                      <i class="fas fa-cube" aria-hidden="true"></i>
                    {% when "bibtex" %}
                      <i class="fas fa-quote-right" aria-hidden="true"></i>
                    {% else %}
                      <i class="fas fa-external-link-alt" aria-hidden="true"></i>
                  {% endcase %}
                  <span>{{ resource.label }}</span>
                </a>
              {% endfor %}

              {% if link.notes %}
                <strong>
                  <i style="color: #e74d3c;">{{ link.notes }}</i>
                </strong>
              {% endif %}

              {% if link.others %}
                {{ link.others }}
              {% endif %}

            </div>
          </div>
        </div>
      </li>

    {% endfor %}

  </ol>
</div>
