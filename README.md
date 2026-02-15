export const metadata = {
  title: "Recuerdos by Valentina",
  description: "Detalles personalizados para momentos inolvidables",
};

export default function RootLayout({ children }) {
  return (
    <html lang="es">
      <body style={{ margin: 0, fontFamily: "Arial, sans-serif", background: "#fff5f8" }}>
        {children}
      </body>
    </html>
  );
}
