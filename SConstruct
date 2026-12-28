# Documentation build for a Zensical project.
#
# This SConstruct is self-contained and project-agnostic: everything specific to
# a project is read from zensical.toml (which must sit next to this file), so the
# file can be dropped unchanged into any Zensical documentation project. The
# sources live under the config's docs_dir as Markdown and are built two ways:
#
#   scons html    build the HTML site (zensical) into <site_dir>
#   scons pdf     build a single <site_name>.pdf (pandoc + WeasyPrint)
#   scons doc     build both
#
# (doc-html / doc-pdf are accepted as aliases of html / pdf.) The PDF mirrors the
# nav from zensical.toml section for section: the nav tree is linearised into one
# Markdown document whose heading hierarchy reproduces the nav, so the PDF's
# sections and table of contents match the HTML site rather than a flat page
# list. The docs root index.md opens the document as front matter (ahead of the
# table of contents, and dropped from the numbered nav body so it is not repeated)
# and running header/footer are prepended, then print.css turns the whole thing
# into paged media. There is no LaTeX step.
#
# The toolchain -- zensical, pandoc and weasyprint -- must be on PATH. In a
# project with a virtualenv that means activating it first (the current
# environment, including PATH, is passed through to the build). Rendering the
# BOM-style table macros additionally needs pandas and tabulate; when zensical or
# those packages are missing, macro expansion is skipped rather than failing, so
# the rest of the PDF still builds.

import datetime
import glob
import os
import re
import subprocess
import tempfile
import tomllib
from html import escape as html_escape
from pathlib import Path

# --- Project configuration ---------------------------------------------------
# zensical.toml is the single source of truth and lives next to this SConstruct.

root = Dir("#").abspath
config_file = File("#zensical.toml")
project = tomllib.loads(open(config_file.srcnode().abspath, "rb").read().decode())["project"]

docs_dir = project.get("docs_dir", "docs")
docdir = Dir("#" + docs_dir).srcnode().abspath
site_name = project.get("site_name", "Documentation")
site_dir = project.get("site_dir", "site")

# Product-line branding for the PDF page header, from [project.extra].
extra = project.get("extra", {})
series = extra.get("nwdaq_series", "")
series_color = extra.get("nwdaq_series_color", "#729fcf")
# Label of the large bar under the document title; "<series> series" unless set.
series_title = extra.get("nwdaq_series_title", series + " series")


def darken(hex_color, factor=0.7):
	"""Scale a #rrggbb colour towards black by `factor` (0..1); used to derive a
	darker heading colour from the series colour. Non-#rrggbb input is returned
	unchanged."""
	match = re.fullmatch(r"#?([0-9a-fA-F]{6})", hex_color.strip())
	if not match:
		return hex_color
	channels = (int(match.group(1)[i:i + 2], 16) for i in (0, 2, 4))
	return "#" + "".join("%02x" % max(0, min(255, round(c * factor))) for c in channels)


# Heading colour: the series colour, a little darker for contrast on white.
series_color_dark = darken(series_color)

# Output naming mirrors the kimake Makefile so the PDF sits alongside the other
# per-version build artifacts: out/<version>/<base-name>-<version>-doc.pdf, where
# base-name is this repository's directory name (as in the Makefile's BASE_NAME).
base_name = os.path.basename(root)

# Version: an explicit VERSION (scons VERSION=... or the environment) wins,
# otherwise `git describe`, otherwise "unknown". Kept generic so the template is
# not tied to any project's version scheme.
def git_version():
	try:
		return subprocess.check_output(
			["git", "describe", "--tags", "--always", "--dirty"],
			cwd=root, text=True, stderr=subprocess.DEVNULL).strip()
	except Exception:
		return ""

VERSION = ARGUMENTS.get("VERSION") or os.environ.get("VERSION") or git_version() or "unknown"

# The current environment (hence PATH, so an activated virtualenv's zensical,
# pandoc and weasyprint) is passed straight through to every command.
env = Environment(ENV=os.environ, VERSION=VERSION)


# --- Nav helpers: linearise the zensical nav into one Markdown document -------

def flatten_nav(nav):
	"""Return the nav's Markdown targets in order (used for dependency tracking).
	An entry is a bare path or a single-key mapping to a path (page) or a list
	(section)."""
	pages = []
	for entry in nav:
		if isinstance(entry, str):
			pages.append(entry)
		elif isinstance(entry, dict):
			for _title, target in entry.items():
				if isinstance(target, str):
					pages.append(target)
				elif isinstance(target, list):
					pages.extend(flatten_nav(target))
	return pages


_FENCE = re.compile(r"^\s*(```+|~~~+)")
_HEADING = re.compile(r"^(#{1,6})(?=\s|$)")


def shift_headings(text, by):
	"""Shift every ATX heading in text down by `by` levels (capped at 6), leaving
	headings inside fenced code blocks untouched, so a page's content nests below
	the heading of its nav section."""
	if by <= 0:
		return text
	out = []
	in_fence = False
	for line in text.splitlines():
		if _FENCE.match(line):
			in_fence = not in_fence
		elif not in_fence:
			match = _HEADING.match(line)
			if match:
				line = "#" * min(len(match.group(1)) + by, 6) + line[match.end(1):]
		out.append(line)
	return "\n".join(out)


def make_macro_expander():
	"""Return expand(text, page_path)->text replicating Zensical's macro and
	table-reader preprocessing (so {{ pd_read_csv(...) | ... }} tables render in
	the PDF exactly as on the site), or an identity function when Zensical/Jinja2
	are unavailable. The macros module and options are read from zensical.toml, so
	this stays project-agnostic."""
	try:
		import jinja2
		from zensical.extensions.macros import (
			MacroEnv, _load_module, _fix_url, _pretty, _get_git_info, _now)
		from zensical.extensions.table_reader import (
			_get_table_readers, _convert_to_md_table, _add_indentation)
	except Exception:
		return lambda text, page_path=None: text

	macros_cfg = (project.get("markdown_extensions", {})
		.get("zensical", {}).get("extensions", {}).get("macros", {}))
	module_name = macros_cfg.get("module_name", "main")
	on_error_fail = macros_cfg.get("on_error_fail", False)

	macro_env = MacroEnv(conf={}, verbose=False)
	_load_module(macro_env, module_name, Path(root))

	base_filters = {
		"pretty": _pretty,
		"fix_url": _fix_url,
		"add_indentation": _add_indentation,
		"convert_to_md_table": _convert_to_md_table,
	}

	def expand(text, page_path=None):
		if "{{" not in text and "{%" not in text:
			return text
		jenv = jinja2.Environment(
			block_start_string=macros_cfg.get("j2_block_start_string", "{%"),
			block_end_string=macros_cfg.get("j2_block_end_string", "%}"),
			variable_start_string=macros_cfg.get("j2_variable_start_string", "{{"),
			variable_end_string=macros_cfg.get("j2_variable_end_string", "}}"),
			comment_start_string=macros_cfg.get("j2_comment_start_string", "{#"),
			comment_end_string=macros_cfg.get("j2_comment_end_string", "#}"),
		)
		jenv.filters.update(base_filters)
		jenv.filters.update(macro_env.filters)
		jenv.globals.update(macro_env.macros)
		jenv.globals.update(macro_env.variables)
		# The same core globals Zensical exposes to page macros, so a page can
		# reference e.g. {{ git.short_tag }} in the PDF exactly as on the site.
		jenv.globals["git"] = _get_git_info()
		jenv.globals["now"] = _now
		jenv.globals["config"] = project
		jenv.globals.update(_get_table_readers(
			Path(root), docs_dir=docs_dir, page_path=page_path, data_path="."))
		try:
			return jenv.from_string(text).render()
		except Exception:
			if on_error_fail:
				raise
			return text

	return expand


expand_macros = make_macro_expander()


_LINK = re.compile(r'(\]\(|src=")([^)"\s#]+)')
_URL_SCHEME = re.compile(r"^[a-zA-Z][a-zA-Z0-9+.-]*:")


def rebase_links(text, page_path):
	"""Rewrite page-relative link and image targets (Markdown `](...)` and HTML
	`src="..."`) to be relative to docs_dir. The site resolves them against the
	page's own directory, but in the PDF every page is concatenated into one
	document resolved against docs_dir (pandoc --resource-path), so a page in a
	subdirectory referencing ../assets/x.svg would otherwise break. A target is
	only rewritten when the rebased file exists, leaving URLs, anchors and
	already docs-root-relative paths untouched."""
	base = os.path.dirname(page_path)
	if not base:
		return text

	def fix(match):
		target = match.group(2)
		if _URL_SCHEME.match(target) or target.startswith("/"):
			return match.group(0)
		rebased = os.path.normpath(os.path.join(base, target))
		if os.path.exists(os.path.join(docdir, rebased)):
			return match.group(1) + rebased
		return match.group(0)

	return _LINK.sub(fix, text)


# A pipe table followed by a pymdownx.blocks.caption table caption block, as the
# site renders it ("/// table-caption").
_TABLE_CAPTION = re.compile(
	r"((?:^\|[^\n]*\n)+)\n*^/// table-caption *\n(.*?)\n^/// *$",
	re.MULTILINE | re.DOTALL)


def table_captions(text):
	"""Convert table caption blocks to pandoc fenced divs, which pandoc's gfm
	reader understands (it has no table captions). print.css numbers them."""
	return _TABLE_CAPTION.sub(
		lambda m: ":::: table-figure\n%s\n::: table-caption\n%s\n:::\n::::\n"
			% (m.group(1), m.group(2).strip()),
		text)


def read_page(path):
	"""Read a nav page and expand its Zensical macros, as the site build would."""
	text = open(os.path.join(docdir, path), encoding="utf-8").read()
	return table_captions(rebase_links(expand_macros(text, page_path=path), path))


def nav_body(nav, depth=1):
	"""Linearise the nav tree into a single Markdown body that mirrors its
	hierarchy. A section title becomes a synthesised heading at its nesting depth
	and each page's own headings are shifted down to nest beneath it. A bare
	index.md as a section's first child is that section's landing page (the
	mkdocs/zensical section-index convention): its own H1 stands in for the
	section heading, so no title is synthesised for it. print.css then starts each
	H1 (top-level chapter) and H2 (section) on a fresh page."""
	parts = []
	for entry in nav:
		if isinstance(entry, str):
			parts.append(shift_headings(read_page(entry), depth - 1))
		elif isinstance(entry, dict):
			for title, target in entry.items():
				if isinstance(target, str):
					parts.append(shift_headings(read_page(target), depth - 1))
				elif isinstance(target, list):
					children = target
					if children and isinstance(children[0], str) \
							and os.path.basename(children[0]) == "index.md":
						parts.append(shift_headings(read_page(children[0]), depth - 1))
						children = children[1:]
					else:
						parts.append("#" * depth + " " + title)
					parts.append(nav_body(children, depth + 1))
	return "\n\n".join(part for part in parts if part.strip())


# --- Source lists ------------------------------------------------------------

# The docs root index (index.md, the site homepage) is used as the PDF's opening
# pages, ahead of the table of contents, rather than as a numbered chapter -- so
# it is dropped from the linearised nav body below to avoid appearing twice.
FRONT_PAGE = "index.md"


def strip_front(nav, front=FRONT_PAGE):
	"""Return the nav with the top-level entry pointing at the front page removed
	(nested index.md section-landing pages are kept)."""
	result = []
	for entry in nav:
		if isinstance(entry, str):
			if entry == front:
				continue
		elif isinstance(entry, dict) and len(entry) == 1:
			(_title, target), = entry.items()
			if target == front:
				continue
		result.append(entry)
	return result


nav = project.get("nav", [])
pages = [File("#" + docs_dir + "/" + page) for page in flatten_nav(nav)]
css_files = [File("#" + docs_dir + "/" + css) for css in project.get("extra_css", [])]
print_css = File("#" + docs_dir + "/css/print.css")
front = File("#" + docs_dir + "/" + FRONT_PAGE)
logo_rel = project.get("theme", {}).get("logo")
logo = File("#" + docs_dir + "/" + logo_rel) if logo_rel else None
all_md = [File(path) for path in glob.glob(os.path.join(docdir, "**", "*.md"), recursive=True)]


# --- QR code: the product landing-page link, generated with qrencode ---------
# A build artifact (gitignored), not source: it is regenerated into the docs
# assets dir so both the HTML site and the PDF can embed it as assets/qr.svg. The
# encoded URL is the product landing page, keyed by the product name (this repo's
# directory name, as used for the build artifacts).
qr_url = "https://nwdaq.com/l/%s" % base_name
qr = env.Command(
	target = File("#" + docs_dir + "/assets/qr.svg"),
	source = [],
	action = Action('qrencode -t SVG -m 2 -o "$TARGET" "%s"' % qr_url,
		"Generating product-link QR code"),
)
# Rebuild the QR when the encoded URL changes, even though it has no file source.
env.Depends(qr, env.Value(qr_url))


# --- HTML: the whole docs_dir tree is rendered by zensical -------------------

html = env.Command(
	target = File("#" + site_dir + "/index.html"),
	source = all_md + [config_file] + css_files + qr,
	action = Action("cd %s && zensical build" % root, "Building HTML documentation with zensical"),
)
env.Alias("html", html)
env.Alias("doc-html", html)


# --- PDF: nav pages concatenated by pandoc, rendered by WeasyPrint -----------

def build_pdf(target, source, env):
	"""Render the nav pages into a single PDF via pandoc + WeasyPrint.

	The page furniture -- the site name brand mark, the coloured product-series bar and
	the version/build footer -- is injected as position:fixed elements before the
	body, so WeasyPrint repeats it on every page; print.css places it. The series
	label and colour come from [project.extra] in zensical.toml."""
	version = env.get("VERSION", "unknown")
	built = datetime.datetime.now().strftime("%Y-%m-%d %H:%M")

	# Front matter: the docs root index.md, rendered to a self-contained HTML
	# fragment (macros expanded, images embedded) and placed ahead of the table of
	# contents as the PDF's opening pages. It is kept out of the numbered nav body
	# (see strip_front), so it opens the document instead of being chapter one.
	# print.css lets it flow rather than breaking a page per section.
	cover = ""
	front_path = front.srcnode().abspath
	if os.path.isfile(front_path):
		markdown = expand_macros(open(front_path, encoding="utf-8").read(), page_path=FRONT_PAGE)
		fragment = subprocess.run(
			["pandoc", "--from=gfm+fenced_divs+implicit_figures", "--to=html", "--embed-resources", "--resource-path", docdir],
			input=markdown, capture_output=True, text=True, cwd=docdir).stdout
		# A full-width series bar under the document title: the same coloured band
		# as the running header, but larger, placed right after the first heading.
		# A function replacement keeps the label/colour literal (no backref magic).
		title_bar = '<div class="pdf-title-bar" style="background:%s">%s</div>' % (
			html_escape(series_color, quote=True), html_escape(series_title))
		fragment = re.sub(r"</h1>", lambda m: "</h1>\n" + title_bar, fragment, count=1)
		# The empty div is the section's first child, so it flows on the first page;
		# print.css positions it absolutely as the title-page header doodle. (A ::after
		# pseudo-element would attach to the section's last fragment instead.)
		cover = '<section class="pdf-front"><div class="pdf-doodle"><div></div></div>%s</section>\n' % fragment

	# Page furniture (repeated on every page by print.css): the site name brand mark
	# and the coloured series bar at the top, and the version/build stamp at the
	# bottom-left. The current section name (top-right) is filled per page from a
	# CSS string, so it lives in print.css, not here. Then the front matter and an
	# H1 heading for the table of contents (pandoc emits the TOC right after this,
	# so the heading lands above it and picks up the normal H1 styling).
	header = tempfile.NamedTemporaryFile("w", suffix=".html", delete=False, encoding="utf-8")
	# Expose the series colours to print.css as custom properties, so the
	# stylesheet can colour headings from the configured series colour.
	header.write(
		'<style>:root{--series-color:%s;--series-color-dark:%s;}</style>\n'
		% (html_escape(series_color, quote=True), html_escape(series_color_dark, quote=True))
	)
	header.write(
		'<div class="pdf-brand">%s</div>\n'
		'<div class="pdf-series-bar" style="background:%s">%s</div>\n'
		'<div class="pdf-running-footer">Version %s<br/>Built %s</div>\n'
		% (html_escape(site_name), html_escape(series_color, quote=True), html_escape(series), version, built)
	)
	header.write(cover)
	header.write('<h1 class="toc-heading">Contents</h1>\n')
	header.close()

	# The body is the nav tree linearised into one Markdown document, so its
	# heading hierarchy (and hence the PDF's sections and TOC) mirror the nav.
	body = tempfile.NamedTemporaryFile("w", suffix=".md", delete=False, encoding="utf-8")
	body.write(nav_body(strip_front(nav)))
	body.close()

	command = [
		"pandoc",
		"--from=gfm+fenced_divs+implicit_figures",
		"--standalone",
		"--embed-resources",
		"--pdf-engine=weasyprint",
		"--toc",
		"--toc-depth=3",
		"--number-sections",
		"--metadata", "title=" + site_name,
		"--metadata", "date=" + datetime.date.today().isoformat(),
		"--resource-path", docdir,
	]
	for css in css_files:
		command += ["--css", css.srcnode().abspath]
	command += [
		"--css", print_css.srcnode().abspath,
		"--include-before-body", header.name,
		"--output", target[0].abspath,
		body.name,
	]
	try:
		return subprocess.run(command, cwd=docdir).returncode
	finally:
		os.unlink(header.name)
		os.unlink(body.name)


pdf_sources = pages + css_files + [print_css, config_file] + qr
if os.path.isfile(front.srcnode().abspath):
	pdf_sources.append(front)
if logo is not None and os.path.isfile(logo.srcnode().abspath):
	pdf_sources.append(logo)

pdf = env.Command(
	target = File("#out/%s/%s-%s-doc.pdf" % (VERSION, base_name, VERSION)),
	source = pdf_sources,
	action = Action(build_pdf, "Building PDF documentation with pandoc + WeasyPrint"),
)
# The BOM macro reads generated CSVs under out/; SCons cannot see that dependency
# from the nav, so always rebuild the PDF when asked rather than cache it stale.
env.AlwaysBuild(pdf)
env.Alias("pdf", pdf)
env.Alias("doc-pdf", pdf)

env.Alias("doc", [html, pdf])

# Bare `scons` builds the PDF, the artifact this file exists for.
env.Default(pdf)
