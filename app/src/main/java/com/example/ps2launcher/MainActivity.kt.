package com.example.ps2launcher

import android.app.Activity
import android.content.ClipData
import android.content.ComponentName
import android.content.Intent
import android.content.SharedPreferences
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.graphics.Color
import android.graphics.Typeface
import android.net.Uri
import android.os.Bundle
import android.provider.DocumentsContract
import android.view.Gravity
import android.view.KeyEvent
import android.view.View
import android.view.ViewGroup
import android.widget.*
import android.media.AudioAttributes
import android.media.MediaPlayer
import java.io.FileInputStream
import java.nio.ByteBuffer
import java.nio.ByteOrder
import kotlin.concurrent.thread

data class Game(
    val name: String,
    val uri: Uri,
    val serial: String?,
    val cover: Bitmap?
)

data class Emu(val label: String, val pkg: String, val activity: String)

object Ps2Id {
    private val boot2 = Regex("BOOT2\\s*=\\s*cdrom0:\\\\?([A-Za-z]{4})_(\\d{3})\\.(\\d{2})")

    // Le o serial (ex.: SLUS-20946) do SYSTEM.CNF de uma ISO ISO9660 com setores de 2048 bytes.
    fun readSerial(ctx: android.content.Context, uri: Uri): String? {
        return try {
            ctx.contentResolver.openFileDescriptor(uri, "r")?.use { pfd ->
                FileInputStream(pfd.fileDescriptor).channel.use { ch ->
                    fun read(pos: Long, len: Int): ByteArray {
                        val b = ByteBuffer.allocate(len)
                        ch.position(pos)
                        while (b.hasRemaining() && ch.read(b) > 0) { }
                        return b.array()
                    }
                    val pvd = read(16L * 2048, 2048)
                    if (String(pvd, 1, 5, Charsets.US_ASCII) != "CD001") return null
                    val rootLba = ByteBuffer.wrap(pvd, 156 + 2, 4).order(ByteOrder.LITTLE_ENDIAN).int
                    val rootSize = ByteBuffer.wrap(pvd, 156 + 10, 4).order(ByteOrder.LITTLE_ENDIAN).int
                    val dir = read(rootLba.toLong() * 2048, rootSize.coerceIn(2048, 65536))
                    var off = 0
                    while (off < dir.size) {
                        val len = dir[off].toInt() and 0xFF
                        if (len == 0) { off = (off / 2048 + 1) * 2048; continue }
                        val nameLen = dir[off + 32].toInt() and 0xFF
                        val name = String(dir, off + 33, nameLen, Charsets.US_ASCII)
                        if (name.startsWith("SYSTEM.CNF")) {
                            val lba = ByteBuffer.wrap(dir, off + 2, 4).order(ByteOrder.LITTLE_ENDIAN).int
                            val txt = String(read(lba.toLong() * 2048, 512), Charsets.US_ASCII)
                            val m = boot2.find(txt) ?: return null
                            val (a, b, c) = m.destructured
                            return "${a.uppercase()}-$b$c"
                        }
                        off += len
                    }
                    null
                }
            }
        } catch (e: Exception) { null }
    }
}

class MainActivity : Activity() {
    private var boot: MediaPlayer? = null
    private val exts = setOf("iso", "chd", "gz", "mdf", "bin", "cso", "ciso")
    private val emus = listOf(
        Emu("NetherSX2 / AetherSX2", "xyz.aethersx2.android", "xyz.aethersx2.android.EmulationActivity"),
        Emu("NetherSX2 Turnip", "xyz.aethersx2.tturnip", "xyz.aethersx2.android.EmulationActivity")
    )
    private val games = mutableListOf<Game>()
    private var selected = 0
    private lateinit var prefs: SharedPreferences
    private lateinit var list: ListView
    private lateinit var title: TextView
    private lateinit var footer: TextView
    private lateinit var adapter: BaseAdapter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        prefs = getSharedPreferences("cfg", MODE_PRIVATE)

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setBackgroundColor(Color.rgb(15, 20, 25))
        }
        val header = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
            gravity = Gravity.CENTER_VERTICAL
            setBackgroundColor(Color.rgb(170, 175, 185))
            setPadding(24, 16, 24, 16)
        }
        val logo = TextView(this).apply {
            text = "PS2 LOADER"
            textSize = 26f
            setTypeface(null, Typeface.BOLD)
            setTextColor(Color.WHITE)
        }
        title = TextView(this).apply {
            textSize = 14f
            setTextColor(Color.rgb(30, 30, 40))
            gravity = Gravity.END
            layoutParams = LinearLayout.LayoutParams(0, ViewGroup.LayoutParams.WRAP_CONTENT, 1f)
            setOnClickListener { toggleEmu() }
        }
        header.addView(logo)
        header.addView(title)

        list = ListView(this).apply {
            divider = null
            layoutParams = LinearLayout.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, 0, 1f)
            setOnItemClickListener { _, _, pos, _ -> selected = pos; launch(games[pos]) }
        }
        adapter = object : BaseAdapter() {
            override fun getCount() = games.size
            override fun getItem(p: Int) = games[p]
            override fun getItemId(p: Int) = p.toLong()
            override fun getView(p: Int, v: View?, parent: ViewGroup?): View {
                val row = (v as? LinearLayout) ?: LinearLayout(this@MainActivity).apply {
                    orientation = LinearLayout.HORIZONTAL
                    gravity = Gravity.CENTER_VERTICAL
                    setPadding(32, 10, 32, 10)
                    addView(ImageView(this@MainActivity).apply {
                        layoutParams = LinearLayout.LayoutParams(96, 96).apply { rightMargin = 24 }
                        scaleType = ImageView.ScaleType.CENTER_CROP
                    })
                    addView(TextView(this@MainActivity).apply { textSize = 20f })
                }
                val img = row.getChildAt(0) as ImageView
                val tv = row.getChildAt(1) as TextView
                val g = games[p]
                img.setImageBitmap(g.cover)
                img.visibility = if (g.cover != null) View.VISIBLE else View.GONE
                tv.text = g.name
                tv.setTextColor(if (p == selected) Color.YELLOW else Color.WHITE)
                return row
            }
        }
        list.adapter = adapter

        footer = TextView(this).apply {
            textSize = 13f
            setTextColor(Color.rgb(30, 30, 40))
            setBackgroundColor(Color.rgb(170, 175, 185))
            setPadding(24, 12, 24, 12)
            text = "Toque num jogo para abrir. Toque aqui para escolher a pasta."
            setOnClickListener { pickFolder() }
        }
        root.addView(header)
        root.addView(list)
        root.addView(footer)
        setContentView(root)
        refreshTitle()
        playBoot()

        val saved = prefs.getString("tree", null)
        if (saved == null) pickFolder() else scan(Uri.parse(saved))
    }

    // Toca res/raw/boot.(ogg|mp3|wav) se o arquivo existir. Sem o arquivo, fica em silencio.
    private fun playBoot() {
        val id = resources.getIdentifier("boot", "raw", packageName)
        if (id == 0) return
        try {
            boot = MediaPlayer.create(this, id)?.apply {
                setAudioAttributes(AudioAttributes.Builder()
                    .setUsage(AudioAttributes.USAGE_GAME)
                    .setContentType(AudioAttributes.CONTENT_TYPE_SONIFICATION).build())
                setOnCompletionListener { it.release(); boot = null }
                start()
            }
        } catch (e: Exception) { }
    }

    override fun onDestroy() {
        boot?.release(); boot = null
        super.onDestroy()
    }

    private fun emu() = emus[prefs.getInt("emu", 0).coerceIn(0, emus.size - 1)]

    private fun toggleEmu() {
        prefs.edit().putInt("emu", (prefs.getInt("emu", 0) + 1) % emus.size).apply()
        refreshTitle()
    }

    private fun refreshTitle() { title.text = "Jogos (${emu().label})" }

    private fun pickFolder() {
        val i = Intent(Intent.ACTION_OPEN_DOCUMENT_TREE).addFlags(
            Intent.FLAG_GRANT_READ_URI_PERMISSION or Intent.FLAG_GRANT_PERSISTABLE_URI_PERMISSION)
        startActivityForResult(i, 1)
    }

    override fun onActivityResult(req: Int, res: Int, data: Intent?) {
        super.onActivityResult(req, res, data)
        val uri = data?.data
        if (req == 1 && res == RESULT_OK && uri != null) {
            contentResolver.takePersistableUriPermission(uri, Intent.FLAG_GRANT_READ_URI_PERMISSION)
            prefs.edit().putString("tree", uri.toString()).apply()
            scan(uri)
        }
    }

    private class Found(val isoName: String, val uri: Uri, val ext: String)

    private fun scan(tree: Uri) {
        thread {
            val isos = mutableListOf<Found>()
            val arts = HashMap<String, Uri>()
            var gameIndex: Uri? = null
            val rootId = DocumentsContract.getTreeDocumentId(tree)
            walk(tree, rootId, 0, isos, arts) { gameIndex = it }

            val names = gameIndex?.let { loadGameIndex(it) } ?: emptyMap()
            val result = isos.map { f ->
                val serial = if (f.ext == "iso") Ps2Id.readSerial(this, f.uri) else null
                val name = serial?.let { names[it.lowercase()] } ?: f.isoName
                val cover = serial?.let { s ->
                    arts[s.replace('-', '_').let { it.substring(0, 4) + "_" + it.substring(5, 8) + "." + it.substring(8) }.uppercase()]
                }?.let { decodeThumb(it) }
                Game(name, f.uri, serial, cover)
            }.sortedBy { it.name.lowercase() }

            runOnUiThread {
                games.clear(); games.addAll(result)
                selected = 0
                adapter.notifyDataSetChanged()
                if (games.isEmpty()) Toast.makeText(this, "Nenhum jogo encontrado", Toast.LENGTH_LONG).show()
            }
        }
    }

    private fun walk(
        tree: Uri, docId: String, depth: Int,
        out: MutableList<Found>, arts: HashMap<String, Uri>, onIndex: (Uri) -> Unit
    ) {
        if (depth > 3) return
        val children = DocumentsContract.buildChildDocumentsUriUsingTree(tree, docId)
        val cols = arrayOf(
            DocumentsContract.Document.COLUMN_DOCUMENT_ID,
            DocumentsContract.Document.COLUMN_DISPLAY_NAME,
            DocumentsContract.Document.COLUMN_MIME_TYPE)
        val artRe = Regex("(?i)^([A-Z]{4}_\\d{3}\\.\\d{2})_COV\\.(png|jpg|jpeg)$")
        contentResolver.query(children, cols, null, null, null)?.use { c ->
            while (c.moveToNext()) {
                val id = c.getString(0); val name = c.getString(1); val mime = c.getString(2)
                if (mime == DocumentsContract.Document.MIME_TYPE_DIR) {
                    walk(tree, id, depth + 1, out, arts, onIndex)
                    continue
                }
                val uri = DocumentsContract.buildDocumentUriUsingTree(tree, id)
                val ext = name.substringAfterLast('.', "").lowercase()
                val art = artRe.find(name)
                when {
                    name.equals("GameIndex.yaml", true) -> onIndex(uri)
                    art != null -> arts[art.groupValues[1].uppercase()] = uri
                    ext in exts -> out.add(Found(name.substringBeforeLast('.'), uri, ext))
                }
            }
        }
    }

    // Le o GameIndex.yaml do PCSX2: "SLUS-20946:" seguido de "  name: ...".
    private fun loadGameIndex(uri: Uri): Map<String, String> {
        val map = HashMap<String, String>()
        try {
            contentResolver.openInputStream(uri)?.bufferedReader()?.use { r ->
                var serial: String? = null
                val head = Regex("^([A-Za-z]{4}-\\d{5}):")
                r.forEachLine { line ->
                    val h = head.find(line)
                    if (h != null) serial = h.groupValues[1].lowercase()
                    else if (serial != null && line.trimStart().startsWith("name:")) {
                        map[serial!!] = line.substringAfter("name:").trim().trim('"')
                        serial = null
                    }
                }
            }
        } catch (e: Exception) { }
        return map
    }

    private fun decodeThumb(uri: Uri): Bitmap? = try {
        val o = BitmapFactory.Options().apply { inJustDecodeBounds = true }
        contentResolver.openInputStream(uri)?.use { BitmapFactory.decodeStream(it, null, o) }
        var s = 1
        while (o.outWidth / (s * 2) >= 128) s *= 2
        val o2 = BitmapFactory.Options().apply { inSampleSize = s }
        contentResolver.openInputStream(uri)?.use { BitmapFactory.decodeStream(it, null, o2) }
    } catch (e: Exception) { null }

    private fun launch(g: Game) {
        val e = emu()
        val i = Intent(Intent.ACTION_MAIN).apply {
            component = ComponentName(e.pkg, e.activity)
            putExtra("bootPath", g.uri.toString())
            clipData = ClipData.newRawUri("game", g.uri)
            addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION or
                Intent.FLAG_ACTIVITY_CLEAR_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP or
                Intent.FLAG_ACTIVITY_NEW_TASK)
        }
        try { startActivity(i) }
        catch (ex: Exception) {
            Toast.makeText(this, "Nao foi possivel abrir ${e.label}", Toast.LENGTH_LONG).show()
        }
    }

    override fun onKeyDown(keyCode: Int, event: KeyEvent): Boolean {
        if (games.isEmpty()) return super.onKeyDown(keyCode, event)
        when (keyCode) {
            KeyEvent.KEYCODE_DPAD_DOWN -> { selected = (selected + 1).coerceAtMost(games.size - 1) }
            KeyEvent.KEYCODE_DPAD_UP -> { selected = (selected - 1).coerceAtLeast(0) }
            KeyEvent.KEYCODE_BUTTON_A, KeyEvent.KEYCODE_DPAD_CENTER, KeyEvent.KEYCODE_ENTER -> {
                launch(games[selected]); return true
            }
            KeyEvent.KEYCODE_BUTTON_Y -> { pickFolder(); return true }
            else -> return super.onKeyDown(keyCode, event)
        }
        footer.text = games[selected].serial?.let { "ID do jogo: $it" } ?: "ID nao identificado"
        adapter.notifyDataSetChanged()
        list.smoothScrollToPosition(selected)
        return true
    }
}
