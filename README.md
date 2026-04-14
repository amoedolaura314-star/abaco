import StickyNav from "@/components/StickyNav";
import NewsGrid from "@/components/NewsGrid";
import AbecedarioSidebar from "@/components/AbecedarioSidebar";
import IbexTicker from "@/components/IbexTicker";
import BookRecommendation from "@/components/BookRecommendation";
import AskBar from "@/components/AskBar";
import SectionIntro from "@/components/SectionIntro";
import SectionContent from "@/components/SectionContent";

const datoOCuentoArticles = [
  { title: "El paro baja en febrero... pero no todo es lo que parece", category: "¿Dato o Cuento?", summary: "Analizamos las cifras reales detrás del titular optimista del Gobierno.", large: true },
  { title: "¿Realmente España crece más que Alemania?", category: "¿Dato o Cuento?", summary: "Comparamos metodologías estadísticas entre ambos países." },
  { title: "El mito de la deuda pública insostenible", category: "¿Dato o Cuento?", summary: "Qué dicen los números versus la narrativa política." },
  { title: "Salario medio vs salario mediano: la trampa estadística", category: "¿Dato o Cuento?", summary: "Por qué la media salarial no refleja la realidad de la mayoría." },
];

const queNoTeLienArticles = [
  { title: "Cuidado con las ofertas de inversión en redes sociales", category: "Que no te líen", summary: "Detectamos tres esquemas fraudulentos activos en Instagram y TikTok.", large: true },
  { title: "Comisiones ocultas en tu hipoteca", category: "Que no te líen", summary: "Lo que tu banco no te cuenta en la letra pequeña." },
  { title: "Phishing bancario: la nueva ola de 2026", category: "Que no te líen", summary: "Cómo identificar correos falsos de Hacienda y tu banco." },
  { title: "Seguros vinculados: ¿obligatorios o imposición?", category: "Que no te líen", summary: "Lo que dice la ley y lo que hacen las entidades." },
];

const alGranoArticles = [
  { title: "5 claves para entender los presupuestos de 2026", category: "Al Grano", summary: "Todo lo que necesitas saber en 2 minutos de lectura.", large: true },
  { title: "Lo que pasó esta semana en los mercados", category: "Al Grano", summary: "IBEX, Wall Street y materias primas en un vistazo." },
  { title: "Tipos de interés: ¿suben o bajan?", category: "Al Grano", summary: "La decisión del BCE explicada sin jerga." },
  { title: "Renta 2025: lo que debes saber antes de abril", category: "Al Grano", summary: "Deducciones, plazos y novedades fiscales clave." },
];

export default function Index() {
  return (
    <div className="min-h-screen">
      <StickyNav />

      {/* IBEX Ticker */}
      <div className="fixed bottom-0 left-0 right-0 z-40">
        <IbexTicker />
      </div>

      {/* Main content with top padding for nav and bottom for ticker */}
      <main className="pt-14 pb-12">
        {/* === PORTADA === */}
        <section id="portada" className="container py-12">
          <div className="grid grid-cols-1 lg:grid-cols-[1fr_320px] gap-8">
            {/* Left: News Grid */}
            <div>
              <div className="mb-8">
                <p className="text-xs font-semibold uppercase tracking-[0.25em] text-accent mb-2">Última hora</p>
                <h1 className="font-editorial text-3xl md:text-4xl font-bold leading-tight">
                  Lo que importa, contado con rigor
                </h1>
              </div>
              <NewsGrid />
              <div className="mt-6">
                <AskBar />
              </div>
            </div>

            {/* Right: Sidebar */}
            <div className="space-y-6">
              <AbecedarioSidebar />
            </div>
          </div>
        </section>

        {/* === DATO O CUENTO === */}
        <SectionIntro
          id="dato-o-cuento"
          title="¿Dato o Cuento?"
          description="Separamos los hechos de la ficción. Aquí verificamos los datos que te cuentan y te damos las herramientas para que juzgues por ti mismo."
        />
        <SectionContent articles={datoOCuentoArticles} />

        {/* === QUE NO TE LÍEN === */}
        <SectionIntro
          id="que-no-te-lien"
          title="Que no te líen"
          description="Te protegemos de fraudes, engaños y malas prácticas. Información clara para que tomes mejores decisiones financieras."
        />
        <SectionContent articles={queNoTeLienArticles} />

        {/* === AL GRANO === */}
        <SectionIntro
          id="al-grano"
          title="Al Grano"
          description="Sin rodeos, sin relleno. Las noticias económicas que necesitas saber, resumidas y explicadas de forma directa."
        />
        <SectionContent articles={alGranoArticles} />
      </main>
    </div>
  );
}
