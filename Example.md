
> Example

```java
package com.java.mail;

import java.io.BufferedOutputStream;
import java.io.BufferedReader;
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.security.KeyStore;
import java.security.KeyStoreException;
import java.security.NoSuchAlgorithmException;
import java.security.NoSuchProviderException;
import java.security.PrivateKey;
import java.security.Security;
import java.security.UnrecoverableKeyException;
import java.security.cert.CertificateException;
import java.security.cert.CertificateFactory;
import java.security.cert.X509Certificate;
import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;
import java.util.Enumeration;
import java.util.Iterator;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Properties;
import java.util.TimeZone;

import javax.activation.DataHandler;
import javax.activation.DataSource;
import javax.mail.Address;
import javax.mail.BodyPart;
import javax.mail.Header;
import javax.mail.MessagingException;
import javax.mail.Multipart;
import javax.mail.Session;
import javax.mail.internet.InternetAddress;
import javax.mail.internet.MimeBodyPart;
import javax.mail.internet.MimeMessage;
import javax.mail.internet.MimeMessage.RecipientType;
import javax.mail.internet.MimeMultipart;

import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;

import com.java.mail.common.ByteArrayDataSource;

import net.markenwerk.utils.mail.smime.SmimeKey;
import net.markenwerk.utils.mail.smime.SmimeState;
import net.markenwerk.utils.mail.smime.SmimeUtil;

public class SMIMEMial_Util {
    private final static Log log = LogFactory.getLog(SMIMEMial_Util.class);
    
    static String security_privatekey = "Baeldung.p12", passwordCert ="password";
    static String security_certificate = "Baeldung.cer";
    static String outputMailFile = "C:/Yash/Mail/SendingMessage_<CurrDate>.eml";// .eml .msg .txt
    static String emlReadFile = "C:/Yash/Mail/SendingMessage_20210210_161644.eml";  // .msg, .eml
    
    
    boolean isSigned, isEncrypted, isStoreMessage;
    public SMIMEMial_Util (boolean isSigned, boolean isEncrypted, boolean isStoreMessage) {
        this.isSigned = isSigned; this.isEncrypted = isEncrypted; this.isStoreMessage = isStoreMessage;
    }
    
    MailParts objParts;
    public void setMailObj(MailParts obj) {
        this.objParts = obj;
    }
    
    X509Certificate cert;
    PrivateKey recipientPrivateKey;
    public void setCets(InputStream privateKeyStream, String passwordCert, InputStream certStream) throws Exception {
        if (isSigned) {
            if (null == certStream) throw new Exception("Empty Stream for Signing Mail");
            
            cert = getX509Certificate(certStream);
        }
        
        if (isEncrypted) {
            if (null == privateKeyStream) {
                throw new Exception("Empty Stream to Encrypt Mail");
            } else if (passwordCert == null || passwordCert == "") {
                throw new Exception("Empty password to Read the Private Key to Encrypt Mail");
            }
            recipientPrivateKey = getPrivateCertificate(privateKeyStream, passwordCert);
        }
    }
    
    private static DateFormat dateFormat = null;
    private static String reportDate, timeZone = "CET";;
    private static final String DATEPATTERN_STR = "yyyyMMdd_HHmmss";
    
    public static void main(String[] args) throws Exception {
        SMIMEMial_Util classObj = new SMIMEMial_Util(true, true, true);
        
        InputStream privateStream = classObj.getCerFileStream(true, security_privatekey);
        InputStream certStream = classObj.getCerFileStream(true, security_certificate);
        classObj.setCets(privateStream, passwordCert, certStream);
        
        SmimeKey mimeKey = new SmimeKey(classObj.recipientPrivateKey, classObj.cert);
        
        // ===== --- SMTP --- =====
        classObj.mailSendSFTP(mimeKey);
        
        // ===== --- IMAP --- =====
        MailParts partsObj = new MailParts();
        classObj.setMailObj(partsObj);
        classObj.readMailIMAP(mimeKey);
        
        log.info("Obj :"+partsObj);
    }
    public void readMailIMAP(SmimeKey mimeKey) {
        log.info(" ===== --- IMAP --- ===== ");
        
        try {
            File emlFile = new File(emlReadFile);
            InputStream source = new FileInputStream(emlFile);
            
            Properties props = System.getProperties();
            Session session_IMAP = Session.getDefaultInstance(props, null);
            MimeMessage message_IMAP = new MimeMessage(session_IMAP, source);
            log.info("MSG: "+ message_IMAP);
            
            fillMailDetails(message_IMAP);
            getMailParts(session_IMAP, message_IMAP, mimeKey);
            
            log.info("Obj:"+objParts);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    public void mailSendSFTP(SmimeKey mimeKey) {
        log.info(" ===== --- SMTP --- ===== ");
        
        try {
        String fromAddr = "yashwanth.merugu@uniper.energy", toAddr = "yashwanth.merugu@uniper.energy";
        Properties props_SMTP = new Properties();
        props_SMTP.put("mail.smtp.host", "smtpmail.uniper.onmicrosoft.com");
        props_SMTP.put("mail.smtp.port", "25");
        
        Session session_SMTP = Session.getInstance(props_SMTP);
        
        String mailSubject = "Test Mail SMIME";
        String bodyText = "Sample String Body Content", bodyType = "text/plain; charset=utf-8";
        
        MimeMessage message_SMTP = new MimeMessage(session_SMTP);
        message_SMTP.setFrom(new InternetAddress(fromAddr));
        message_SMTP.setRecipient(RecipientType.TO, new InternetAddress(toAddr));
        message_SMTP.setSubject(mailSubject);
        message_SMTP.setSentDate(new Date());
        
        List<AttachmentFilesSMTP> attachments = new ArrayList<AttachmentFilesSMTP>();
        
        String fileName = "MailSampleAttachement_"+reportDate+".csv";
        if (fileName != null) {
            AttachmentFilesSMTP att = new AttachmentFilesSMTP();
            att.setFileName(fileName);
            att.setContentType("text/csv");
            
            ByteArrayOutputStream outStream = att.getOutStream();
            BufferedOutputStream bufferedOutputStream = new BufferedOutputStream(outStream);
            for (int i = 0; i < 5; i++) {
                bufferedOutputStream.write("CSV DATA\n".getBytes());
            } bufferedOutputStream.flush();
            
            attachments.add(att);
        }
        
        if (attachments != null && attachments.size() > 0) {
            Multipart multipartContent = new MimeMultipart();
            
            for (Iterator<AttachmentFilesSMTP> it = attachments.iterator(); it.hasNext();) {
                AttachmentFilesSMTP attachment = (AttachmentFilesSMTP) it.next();
                
                InputStream is = attachment.getContent();
                DataSource attachementDataSource = new ByteArrayDataSource(is, attachment.getContentType(), attachment.getFileName());
                
                MimeBodyPart attachmentMimeBody = new MimeBodyPart();
                attachmentMimeBody.setDataHandler(new DataHandler(attachementDataSource));
                attachmentMimeBody.setFileName(attachementDataSource.getName());
                
                multipartContent.addBodyPart(attachmentMimeBody);
            }
            
            if (bodyText != null) {
                MimeBodyPart textBodyPart = new MimeBodyPart();
                textBodyPart.setContent(bodyText, bodyType);
                
                // Add inline image attachments : https://www.codejava.net/java-ee/javamail/embedding-images-into-e-mail-with-javamail
                multipartContent.addBodyPart(textBodyPart);
            }
            message_SMTP.setContent(multipartContent);
        } else {
            message_SMTP.setContent(bodyText, bodyType);
        }
        
        if (isSigned) {
            MimeMessage signMessage = signMessage(session_SMTP, message_SMTP, fromAddr, mimeKey);
            message_SMTP = signMessage;
        }
        
        if (isEncrypted) {
            MimeMessage encryptedSignedMessage = encryptMessage(session_SMTP, message_SMTP, toAddr, mimeKey);
            message_SMTP = encryptedSignedMessage;
        }
        
        if (isStoreMessage) {
            outputMailFile = outputMailFile.replace("<CurrDate>", reportDate);
            message_SMTP.writeTo(System.out);
            message_SMTP.writeTo(new FileOutputStream(outputMailFile));
            emlReadFile = outputMailFile;
        }
        
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    
    
    
    public void fillMailDetails(MimeMessage message_IMAP) throws MessagingException {
        Address[] from = message_IMAP.getFrom();
        objParts.setForm( getMailAddress(from));
        Address[] replyTo = message_IMAP.getReplyTo();
        objParts.setTo( getMailAddress(replyTo));
        objParts.setSubject(message_IMAP.getSubject());
    }
    public static String getMailAddress(Address[] mailIds) {
        StringBuffer buff = new StringBuffer();
        for (int i = 0; i < mailIds.length; i++) {
            buff.append(mailIds[i]);
            if ( (i + 1) < mailIds.length) buff.append(";");
        }
        return buff.toString();
    }
    public void getMailParts(Session session_IMAP, MimeMessage message_IMAP, SmimeKey mimeKey) throws IOException, MessagingException {
        Object content = message_IMAP.getContent();
        
        if (content instanceof MimeMultipart) {
            log.info("===== MimeMultipart Content -----  MailParts");
            
            MimeMultipart multipart = (MimeMultipart) message_IMAP.getContent();
            fillMultiparts(multipart);
        } else if (content instanceof String) {
            log.info("===== String Content");
            
            String bodyString = (String) content;
            objParts.setBodyContent( bodyString.length() > 4000 ? bodyString.substring(0, 4000) : bodyString );
        } else {
            // String mimeType = message_IMAP.getHeader("Content-type", ";");
            String contentType = displayHeadersGetContentType(message_IMAP);
            log.info("===== S/MIME ContentType :"+contentType);
            
            SmimeState smimeState = net.markenwerk.utils.mail.smime.SmimeUtil.getStatus(message_IMAP);
            log.info("===== S/MIME SmimeUtil ContentType ::"+smimeState);
            
            if ( contentType.contains("enveloped-data") || (smimeState == SmimeState.ENCRYPTED) ) {
                objParts.setEncrypted(true);
                MimeMessage decryptedMessage = SmimeUtil.decrypt(session_IMAP, message_IMAP, mimeKey);
                log.info("decryptedMessage:"+decryptedMessage);
                
                getMailParts(session_IMAP, decryptedMessage, mimeKey);
            }
            
            /*if (smimeState == SmimeState.SIGNED) { // When mail only Signed
                obj.setSigned(true);
                boolean validSignature = SmimeUtil.checkSignature(message_IMAP);
                log.info("Mail Entire Signature Status : "+ validSignature);
                obj.setSignatureValid(validSignature);
                
                MimeBodyPart signedContent = SmimeUtil.getSignedContent(message_IMAP);
                //fillMultiparts( (MimeMultipart) signedContent);
                
            }*/
        }
            
        
    }
    public void fillBodyParts(BodyPart bp) throws MessagingException, IOException {
        String contentType = bp.getContentType();
        log.info("===== BodyPart ContentType :"+contentType);
        
        String attachmentName = bp.getFileName();
        InputStream attachmentDataStream = bp.getInputStream();
        
        if (attachmentName != null && attachmentName.length() > 0) {
            objParts.addPart(attachmentName, attachmentDataStream);
        } else {
            BufferedReader reader = new BufferedReader(new InputStreamReader(attachmentDataStream, "UTF-8"));
            StringBuffer sb = new StringBuffer();
            while (reader.ready()) {
                sb.append(reader.readLine());
                sb.append(System.getProperty("line.separator"));
            }
            String bodyString = sb.toString();
            objParts.setBodyContent( bodyString.length() > 4000 ? bodyString.substring(0, 4000) : bodyString );
        }
    }
    public void fillMultiparts(MimeMultipart multipart) throws IOException, MessagingException {
        
        int countParts = multipart.getCount();
        objParts.setMimeMultipart(true);
        objParts.appendMimeMultipartCount("Parts: "+countParts+",");
        
        for (int j = 0; j < countParts; j++) {
            BodyPart bp = multipart.getBodyPart(j);
            
            String contentType = bp.getContentType();
            log.info("===== Multipart ContentType :"+contentType);
            log.info("BodyPart LineCount "+ bp.getLineCount());
            if (contentType.contains("smime-type=signed-data")) {
                
                SmimeState smimeState = net.markenwerk.utils.mail.smime.SmimeUtil.getStatus(multipart);
                log.info("===== S/MIME Multipart ContentType ::"+smimeState);
                if (smimeState == SmimeState.SIGNED) { // When mail only Signed
                    objParts.setSigned(true);
                    boolean validSignature = SmimeUtil.checkSignature(multipart);
                    log.info("Signature Status : "+ validSignature);
                    objParts.setSignatureValid(validSignature);
                }
                
                String attachmentName = bp.getFileName();
                InputStream attachmentDataStream = bp.getInputStream();
                
                if (attachmentName != null && attachmentName.length() > 0) {
                    objParts.addPart(attachmentName, attachmentDataStream);
                }
            } else if (contentType.contains("multipart/mixed;")) {
                
                Object content = bp.getContent();
                if (content instanceof MimeMultipart) {
                    log.info("===== BodyPart MimeMultipart Content");
                    
                    MimeMultipart multipartBody = (MimeMultipart) content;
                    fillMultiparts(multipartBody);
                } else if (content instanceof String) {
                    log.info("===== BodyPart String Content");
                    
                    String bodyString = (String) content;
                    objParts.setBodyContent( bodyString.length() > 4000 ? bodyString.substring(0, 4000) : bodyString );
                }
            } else {
                fillBodyParts(bp);
            }
        }
    }
    /*public void sendMail(Session session, String from, String to, String subject, String content, SmimeKey mimeKey) throws Exception {
        MimeMessage message = new MimeMessage(session);
        message.setFrom(new InternetAddress(from));
        message.setRecipient(RecipientType.TO, new InternetAddress(to));
        message.setSubject(subject);
        message.setContent(content, "text/plain; charset=utf-8");
        MimeMessage encryptedSignedMessage = encryptMessage(session, signMessage(session, message, from, mimeKey), to, mimeKey);
        Transport.send(encryptedSignedMessage);
    }*/
    private MimeMessage signMessage(Session session, MimeMessage message, String from, SmimeKey smimeKey) throws Exception {
        //SmimeKey smimeKey = getSmimeKeyForSender(from);
        return SmimeUtil.sign(session, message, smimeKey);
    }
    private MimeMessage encryptMessage(Session session, MimeMessage message, String to, SmimeKey smimeKey) throws Exception {
        //X509Certificate certificate = getCertificateForRecipient(to);
        return SmimeUtil.encrypt(session, message, smimeKey.getCertificate());
    }
    public String displayHeadersGetContentType(MimeMessage message) throws MessagingException {
        String contentType = "";
        Enumeration<Header> enumer = message.getAllHeaders();
        log.info("===== Headers Start");
        while (enumer.hasMoreElements()) {
            Header header = (Header) enumer.nextElement();
            System.out.printf("%s ~:~ %s%n", header.getName(), header.getValue());
            
            if (header.getName().equalsIgnoreCase("Content-Type")) {
                contentType = header.getValue();
                log.info("ContentType : "+contentType);
            }
        }
        log.info("===== Headers End");
        return contentType;
    }
    
    private PrivateKey getPrivateCertificate(InputStream privateKeyStream, String passwordCert) {
        PrivateKey recipientPrivateKey = null;
        try {
            KeyStore ks = KeyStore.getInstance("PKCS12");
        
            ks.load(privateKeyStream, passwordCert.toCharArray());
            Enumeration<String> aliases = ks.aliases();
            String alias = null;
            while (aliases.hasMoreElements()) {
                alias = aliases.nextElement(); // Alias: Baeldung
                log.info("Certificate Alias: "+ alias);
            }
            recipientPrivateKey = (PrivateKey) ks.getKey(alias, passwordCert.toCharArray());
            // X509Certificate cert = (X509Certificate) ks.getCertificate(alias);
            return recipientPrivateKey;
        } catch (KeyStoreException e) {
            log.error(e, e);
        } catch (NoSuchAlgorithmException e) {
            log.error(e, e);
        } catch (CertificateException e) {
            log.error(e, e);
        } catch (IOException e) {
            log.error(e, e);
        } catch (UnrecoverableKeyException e) {
            log.error(e, e);
        }
        return recipientPrivateKey;
    }
    private X509Certificate getX509Certificate(InputStream inputStream) {
        X509Certificate x509Certificate = null;
        CertificateFactory certificateFactory = null;
        try {
            certificateFactory = CertificateFactory.getInstance("X.509", "BC");
            x509Certificate = (X509Certificate) certificateFactory.generateCertificate(inputStream);
        } catch (CertificateException e) {
            log.error(e, e);
        } catch (NoSuchProviderException e) {
            log.error(e, e);
        }
        return x509Certificate;
    }
    static {
        dateFormat = new SimpleDateFormat(DATEPATTERN_STR);
        TimeZone cetTime = TimeZone.getTimeZone(timeZone);
        dateFormat.setTimeZone(cetTime);
        reportDate = dateFormat.format(new Date());
        
        Security.addProvider(new org.bouncycastle.jce.provider.BouncyCastleProvider());
    }
    public InputStream getCerFileStream(boolean isClassPath, String fileName) throws FileNotFoundException {
        InputStream stream = null;
        if (isClassPath) {
            ClassLoader classLoader = Thread.currentThread().getContextClassLoader();
            stream = classLoader.getResourceAsStream(fileName);
        } else {
            stream = new FileInputStream(fileName);
        }
        return stream;
    }
}

class AttachmentFilesSMTP {
    private String fileName, contentType;
    private ByteArrayOutputStream outStream = new ByteArrayOutputStream();
    
    public byte[] getByteArray() {
        return outStream.toByteArray();
    }
    public InputStream getContent() throws Exception {
        return new ByteArrayInputStream(getByteArray());
    }
    
    public String getFileName() {
        return fileName;
    }
    public void setFileName(String fileName) {
        this.fileName = fileName;
    }
    public String getContentType() {
        return contentType;
    }
    public void setContentType(String contentType) {
        this.contentType = contentType;
    }
    public ByteArrayOutputStream getOutStream() {
        return outStream;
    }
    public void setOutStream(ByteArrayOutputStream outStream) {
        this.outStream = outStream;
    }
}
class MailParts {
    
    private LinkedHashMap<String, InputStream> parts = new LinkedHashMap<String, InputStream>();
    public void addPart(String attachmentName, InputStream attachmentDataStream) {
        parts.put(attachmentName, attachmentDataStream);
    }
    
    private String form, to, subject, bodyContent, mimeMultipartCount = "";
    private boolean isSigned, isEncrypted, isSignatureValid, isMimeMultipart;
    @Override
    public String toString() {
        return "MailParts [parts=" + parts + ", form=" + form + ", to=" + to + ", subject=" + subject + ", bodyContent="
                + bodyContent + ", mimeMultipartCount=" + mimeMultipartCount + ", isSigned=" + isSigned
                + ", isEncrypted=" + isEncrypted + ", isSignatureValid=" + isSignatureValid + ", isMimeMultipart="
                + isMimeMultipart + "]";
    }
    
    public String getForm() {
        return form;
    }
    public void setForm(String form) {
        this.form = form;
    }
    public String getTo() {
        return to;
    }
    public void setTo(String to) {
        this.to = to;
    }
    public String getSubject() {
        return subject;
    }
    public void setSubject(String subject) {
        this.subject = subject;
    }
    public String getBodyContent() {
        return bodyContent;
    }
    public void setBodyContent(String bodyContent) {
        this.bodyContent = bodyContent;
    }
    public String getMimeMultipartCount() {
        return mimeMultipartCount;
    }
    public void appendMimeMultipartCount(String mimeMultipartCount) {
        this.mimeMultipartCount += mimeMultipartCount;
    }
    public boolean isSigned() {
        return isSigned;
    }
    public void setSigned(boolean isSigned) {
        this.isSigned = isSigned;
    }
    public boolean isEncrypted() {
        return isEncrypted;
    }
    public void setEncrypted(boolean isEncrypted) {
        this.isEncrypted = isEncrypted;
    }
    public boolean isSignatureValid() {
        return isSignatureValid;
    }
    public void setSignatureValid(boolean isSignatureValid) {
        this.isSignatureValid = isSignatureValid;
    }
    public boolean isMimeMultipart() {
        return isMimeMultipart;
    }
    public void setMimeMultipart(boolean isMimeMultipart) {
        this.isMimeMultipart = isMimeMultipart;
    }
}
```

log4j.properties

```properties
# Set root logger level to DEBUG and its only appender to A1.
log4j.rootLogger=DEBUG, RFile, console

log4j.logger.com.demo.package=debug,console
log4j.additivity.com.demo.package=false

log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.target=System.out
log4j.appender.console.immediateFlush=true
log4j.appender.console.encoding=UTF-8
log4j.appender.console.threshold=info
  
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.conversionPattern=%d [%t] %-5p %c - %m%n

# File based log output
log4j.appender.RFile.File=${catalina.home}/logs/NeonDashboard.log
log4j.appender.RFile=org.apache.log4j.RollingFileAppender
log4j.appender.RFile.MaxFileSize=10000KB
# Keep 80 backup files
log4j.appender.RFile.MaxBackupIndex=80
log4j.appender.RFile.layout=org.apache.log4j.PatternLayout
log4j.appender.RFile.layout.ConversionPattern=   %5p\t[%d] [%t] (%F:%L) %c \n     \t%m%n\n
```